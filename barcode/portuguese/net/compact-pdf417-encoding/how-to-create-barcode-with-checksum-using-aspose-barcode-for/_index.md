---
category: general
date: 2026-12-30
description: Aprenda a criar código de barras com verificação em C# gerando um código
  de barras Macro PDF417 que inclui metadados a nível de arquivo e um checksum CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: pt
lastmod: 2026-12-30
og_description: Crie código de barras com soma de verificação em C# usando Aspose.BarCode.
  Este tutorial mostra como configurar um código de barras Macro PDF417, definir metadados
  e adicionar uma soma de verificação CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Criar código de barras com checksum em C# – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Como criar código de barras com checksum usando Aspose.BarCode para C#
url: /pt/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Como criar código de barras com checksum usando Aspose.BarCode para C#

Se você precisar **criar código de barras com checksum** em uma aplicação .NET, este guia o conduzirá por todo o processo. Você gerará um código de barras Macro PDF417, adicionará metadados ao nível de arquivo e incorporará um checksum CCITT‑16 — tudo com Aspose.BarCode para C#.

Gerar um código de barras que contém um checksum garante a integridade dos dados quando o código é lido por sistemas downstream. Este tutorial cobre tudo, desde a configuração do projeto até a imagem PNG final, para que você possa copiar o código diretamente para o seu próprio projeto.

## O que você aprenderá

* Como instalar e referenciar a biblioteca Aspose.BarCode.  
* Como configurar um **código de barras Macro PDF417** com texto personalizado.  
* Como definir a aparência do código de barras, como largura do módulo e número de colunas.  
* Como adicionar metadados ao nível de arquivo (ID do arquivo, ID do segmento, nome do arquivo, etc.).  
* Como incorporar um **checksum de código de barras** usando o algoritmo CCITT‑16.  
* Como salvar o código de barras como uma imagem PNG.

## Pré‑requisitos

* .NET 6.0 ou superior (o código também funciona com .NET Framework 4.6+).  
* Visual Studio 2022 (ou qualquer IDE que suporte C#).  
* Uma licença NuGet ativa para **Aspose.BarCode** ou uma chave de avaliação gratuita.  
* Familiaridade básica com a sintaxe C#.

## Etapa 1: Instalar Aspose.BarCode via NuGet

Abra o Console do Gerenciador de Pacotes e execute:

```powershell
Install-Package Aspose.BarCode
```

O pacote adiciona o namespace `Aspose.BarCode.Generation`, que contém a classe `BarcodeGenerator` usada ao longo deste tutorial.

## Etapa 2: Criar um gerador de código de barras para Macro PDF417

O primeiro bloco de código cria uma instância `BarcodeGenerator` que produz um **código de barras Macro PDF417**. O enum `EncodeTypes.MacroPdf417` informa à biblioteca qual simbologia usar, e o segundo argumento fornece o texto legível por humanos.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Por que isso importa:** Inicializar o gerador dentro de uma instrução `using` garante que recursos não gerenciados (como buffers de imagem) sejam liberados automaticamente.

## Etapa 3: Definir a aparência básica do código de barras

Ajustar a largura do módulo (`XDimension`) e o número de colunas determina o tamanho geral e a densidade do código de barras. Essas configurações são essenciais quando o código de barras precisa caber em um tamanho de etiqueta específico.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Por que isso importa:** Um `XDimension` menor produz um código de barras mais compacto, enquanto mais colunas aumentam o espaço horizontal necessário. Escolha valores que correspondam ao seu hardware de impressão.

## Etapa 4: Definir metadados ao nível de arquivo para Macro PDF417

Macro PDF417 permite dividir um grande conjunto de dados em vários símbolos de código de barras. Os campos de metadados (FileId, SegmentId, etc.) permitem que um scanner reconstrua o arquivo original.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Por que isso importa:** Sem metadados adequados, um scanner não pode determinar a ordem dos símbolos segmentados, levando à perda de dados.

## Etapa 5: Adicionar um checksum e informações macro adicionais

Um checksum valida a integridade dos dados codificados. Para Macro PDF417, o algoritmo padrão é CCITT‑16, que pode ser definido explicitamente através da propriedade `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Por que isso importa:** O checksum (`MacroPdf417Checksum`) permite que o scanner detecte erros de transmissão. Os demais campos (tamanho do arquivo, timestamp, remetente, etc.) são opcionais, mas frequentemente necessários em sistemas de logística ou gerenciamento de documentos.

## Etapa 6: Salvar o código de barras como imagem PNG

Por fim, exporte o código de barras gerado para um arquivo PNG. Você pode mudar o formato para JPEG, BMP ou TIFF trocando `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Saída esperada


## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to create macro PDF417 barcode in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [How to create PDF417 barcode image in C# with Macro PDF417 options](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [How to Create PDF417 Barcode with Aspose – Complete Step‑by‑Step Guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)