---
category: general
date: 2026-11-30
description: Crie imagem de código de barras usando Aspose.BarCode PDF417 em C#. Siga
  este tutorial de gerador de código de barras para resultados rápidos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: pt
lastmod: 2026-11-30
og_description: Crie uma imagem de código de barras usando Aspose.BarCode PDF417 em
  C#. Este tutorial de gerador de códigos de barras mostra passo a passo.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Como criar imagem de código de barras com Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Como criar imagem de código de barras com Aspose Barcode PDF417
url: /pt/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar imagem de código de barras com Aspose Barcode PDF417

Se você precisa **criar imagem de código de barras** em uma aplicação .NET, o Aspose.BarCode torna a tarefa simples. Este guia conduz você por um **tutorial completo de gerador de código de barras** que produz um código de barras Macro PDF417, salva‑o como PNG e permite ajustar todos os metadados relevantes.

Você aprenderá como instalar a biblioteca, configurar os parâmetros do Macro PDF417 e verificar a saída. Nenhuma ferramenta externa é necessária — apenas um runtime .NET recente e o pacote NuGet Aspose.BarCode.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 SDK ou superior instalado (o código também funciona com .NET Framework 4.6+).  
* Visual Studio 2022 (ou qualquer IDE que suporte C#).  
* Acesso à internet para baixar o pacote NuGet **Aspose.BarCode**.

Se algum desses itens estiver ausente, instale‑o primeiro; o restante do tutorial assume um ambiente de desenvolvimento funcional.

## Tutorial do gerador de código de barras: instalar Aspose.BarCode

1. Abra sua solução no Visual Studio.  
2. Clique com o botão direito no projeto → **Manage NuGet Packages…**.  
3. Procure por `Aspose.BarCode` e clique em **Install**.  
4. Após a restauração do pacote, adicione as diretivas `using` necessárias no topo do seu arquivo:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Dica profissional:** Alvo `net6.0` ou superior para aproveitar as melhorias de desempenho mais recentes do Aspose.BarCode.

## Como criar imagem de código de barras com Aspose Barcode PDF417

O núcleo do tutorial é um processo de quatro etapas que espelha o trecho de código original, mas adiciona contexto, tratamento de erros e comentários.

### Etapa 1: Inicializar o gerador de código de barras

Crie uma instância de `BarcodeGenerator` para a simbologia `MacroPdf417` e forneça o texto que deseja codificar. O construtor configura automaticamente o gerador para códigos de barras do tipo PDF417.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Por que isso importa:* O enum `EncodeTypes.MacroPdf417` indica ao Aspose que deve usar o formato Macro PDF417, que suporta metadados de segmentação de arquivo úteis para documentos grandes.

### Etapa 2: Definir parâmetros básicos de aparência

Ajuste o tamanho visual do código de barras. `XDimension.Pixels` controla a largura de um único módulo, enquanto `Pdf417.Columns` define quantas colunas aparecem em cada linha.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Por que isso importa:* Um `XDimension` menor gera uma imagem de maior resolução, mas valores muito pequenos podem tornar o código de barras ilegível em scanners de baixa DPI.

### Etapa 3: Definir metadados do Macro PDF417 (segmentação de arquivo)

Macro PDF417 permite incorporar informações como ID do arquivo, número do segmento, total de segmentos e um checksum. Esses campos são opcionais, mas essenciais quando você precisa dividir um arquivo grande em vários códigos de barras.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*Por que isso importa:* Cada propriedade mapeia diretamente para um segmento do bloco de controle do Macro PDF417. Quando um scanner lê o código de barras, ele pode reconstruir o arquivo original usando esses valores.

### Etapa 4: Salvar o código de barras como imagem PNG

Por fim, escreva o código de barras gerado no disco. A opção `BarCodeImageFormat.Png` produz uma imagem sem perdas que mantém bordas nítidas.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Resultado:** Após executar o programa, `ExtPDF417Meta.png` aparece na pasta especificada. Abrir o arquivo mostra um código de barras Macro PDF417 de alto contraste que codifica tanto o texto da carga útil quanto os metadados que você definiu.

## aspose barcode pdf417: verificando o resultado

Você pode confirmar que o código de barras contém os dados esperados usando qualquer aplicativo de scanner PDF417 (existem muitos apps gratuitos para celular). Escaneie o PNG e verifique que:

* O texto legível corresponde a **Åspóse.Barcóde©**.  
* Os campos de metadados (File ID, Segment ID, etc.) aparecem na visualização detalhada do scanner.

Se o scanner relatar erros, verifique o seguinte:

* `XDimension` não está definido abaixo de 1 pixel.  
* Todos os valores numéricos dos metadados estão dentro dos intervalos definidos pela especificação PDF417 (por exemplo, File ID ≤ 2³²‑1).  
* O caminho do arquivo é gravável; caso contrário, será lançada uma `UnauthorizedAccessException`.

## Variações comuns e casos de borda

| Situação | Ajuste |
|-----------|------------|
| **Caracteres Unicode causam problemas de codificação** | Garanta que o arquivo‑fonte esteja salvo com codificação UTF‑8 e passe `EncodeTypes.MacroPdf417` (que suporta Unicode). |
| **Arquivos grandes exigem mais de 20 segmentos** | Aumente `MacroPdf417SegmentsCount` conforme necessário; o valor máximo suportado é 999. |
| **Resolução maior necessária para impressão** | Eleve `XDimension.Pixels` para 4 ou 5 e exporte como `BarCodeImageFormat.Tiff` para saída compatível com CMYK. |
| **Executando no .NET Framework 4.6** | O mesmo código funciona; basta referenciar a versão apropriada da DLL Aspose.BarCode. |

## Exemplo completo e executável

Copie o bloco abaixo para um novo projeto de console (`dotnet new console`) e substitua `YOUR_DIRECTORY` por um caminho de pasta válido na sua máquina.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

Executar o programa imprime uma linha de confirmação e cria o arquivo PNG. Abra a imagem com qualquer visualizador para ver o código de barras gerado.

## Conclusão

Este tutorial mostrou como **criar imagem de código de barras** usando a implementação **Macro PDF417** do Aspose.BarCode. Você instalou a biblioteca, configurou a aparência e os metadados, salvou o resultado e verificou a saída.  

A partir daqui, você pode explorar tutoriais adicionais de **gerador de código de barras**


## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [How to create PDF417 barcode image in C# with Macro PDF417 options](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [How to read barcodes from image using C# with Aspose.BarCode – step‑by‑step guide](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}