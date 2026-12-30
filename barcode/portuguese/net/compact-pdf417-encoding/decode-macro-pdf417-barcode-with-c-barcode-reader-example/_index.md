---
category: general
date: 2026-12-30
description: Decodifique o código de barras Macro PDF417 usando um exemplo de leitor
  de código de barras em C# que mostra como extrair todos os campos Macro PDF417 de
  uma imagem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: pt
lastmod: 2026-12-30
og_description: Decodifique o código de barras macro PDF417 com um exemplo de leitor
  de códigos de barras em C#. Siga o guia passo a passo para ler todos os metadados
  do macro PDF417 a partir de uma imagem.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Decodificar código de barras macro PDF417 com C# – exemplo completo de leitor
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Decodificar código de barras macro PDF417 com exemplo de leitor de código de
  barras em C#
url: /pt/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Decodificar código de barras macro PDF417 com exemplo de leitor de código de barras C#

Se você precisa **decodificar código de barras macro PDF417** em uma aplicação .NET, este tutorial mostra um exemplo completo e pronto‑para‑executar de leitor de código de barras em C#. Você verá como configurar o leitor, iterar sobre os símbolos detectados e obter cada propriedade estendida do Macro PDF417, como ID do arquivo, ID do segmento, checksum e timestamp.

A leitura de dados macro‑PDF417 é comum ao escanear etiquetas de envio, cartões de embarque ou qualquer documento que divida uma carga grande em vários símbolos. Este guia cobre todo o fluxo de trabalho para que você possa integrar a solução em um sistema de ponto de venda, um aplicativo móvel de escaneamento ou um processador em lote de back‑office.

![Processo de decodificação de macro PDF417 em C#](placeholder.png "Processo de decodificação de macro PDF417 em C#")

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 SDK ou posterior (o código também funciona com .NET Framework 4.7+)
* Uma IDE C# (Visual Studio, Rider ou VS Code com a extensão C#)
* O pacote NuGet **GroupDocs.Barcode**, que fornece `BarCodeReader`, `DecodeType` e o grupo de propriedades `Extended.Pdf417`
* Um arquivo de imagem que contenha um código de barras Macro PDF417 (o exemplo usa `ExtPDF417Meta.png`)

> **Dica de especialista:** Se você não tem uma imagem de exemplo, gere uma com um gerador gratuito online de Macro PDF417 e salve‑a como PNG.

## Etapa 1: Instalar a biblioteca de códigos de barras

Abra um terminal na pasta do projeto e execute:

```bash
dotnet add package GroupDocs.Barcode
```

O pacote adiciona a classe `BarCodeReader`, a enumeração `DecodeType` e o objeto `BarCodeResult` que expõe os campos macro `Extended.Pdf417`.

## Etapa 2: Criar um novo projeto de console

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Isso cria um arquivo `Program.cs` onde você colocará o código de demonstração.

## Etapa 3: Adicionar o caminho da imagem e inicializar o leitor

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Por que isso funciona

* **`DecodeType.MacroPdf417`** indica à biblioteca que procure a variante macro, que contém metadados extras além da carga regular do PDF417.  
* **`result.Extended.Pdf417`** expõe os campos adicionais definidos pela norma ISO/IEC 15438 para símbolos macro. Acessá‑los diretamente elimina a necessidade de análise manual.

## Etapa 4: Compilar e executar o exemplo

```bash
dotnet run
```

Você deverá ver uma saída semelhante ao seguinte (os valores dependem da imagem de origem):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

O console imprime tanto a carga legível por humanos (`CodeText`) quanto cada **propriedade estendida do Macro PDF417**. Agora você pode armazenar esses valores em um banco de dados, validar o checksum ou remontar arquivos divididos.

## Exemplo de leitor de código de barras C#: manipulando múltiplos símbolos

Em cenários reais, uma única imagem pode conter vários símbolos Macro PDF417 (por exemplo, um documento de várias páginas). O mesmo laço `foreach` já processa cada símbolo, mas você pode querer agrupá‑los por `MacroPdf417FileId` para reconstruir os dados originais.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Explicação**

* O dicionário usa o ID do segmento como chave, garantindo a ordem correta.  
* `OrderBy` assegura que os segmentos sejam concatenados na sequência definida pela especificação do código de barras.  
* Esse padrão é a forma recomendada de reconstruir uma mensagem grande dividida em vários símbolos Macro PDF417.

## Armadilhas comuns e como evitá‑las

| Problema | Por que acontece | Solução |
|----------|------------------|---------|
| **Nenhum resultado retornado** | A imagem está muito desfocada ou o `DecodeType` está definido como `Pdf417` em vez de `MacroPdf417`. | Certifique‑se de usar `DecodeType.MacroPdf417` e forneça uma imagem de alta resolução (≥300 dpi). |
| **Propriedades estendidas são nulas** | A versão da biblioteca precede as extensões específicas de macro. | Atualize para a versão mais recente do pacote GroupDocs.Barcode. |
| **Ordem dos segmentos incorreta** | Confiar na ordem de `ReadBarCodes()` ao invés do ID do segmento. | Use o ID do segmento (`MacroPdf417SegmentId`) para ordenar, como mostrado acima. |
| **Checksum incompatível** | Código de barras corrompido ou nível de correção de erro incompatível. | Valide `MacroPdf417Checksum` contra um checksum calculado; se falhar, solicite uma nova imagem escaneada. |

## Estendendo o exemplo

Você pode combinar o leitor macro com outros tipos de decodificação em uma única chamada:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Isso é útil quando uma etiqueta mistura um QR code para acesso rápido a URL e um bloco Macro PDF417 para dados em massa. Também demonstra como você pode **ler código de barras em C#** através de múltiplas simbologias sem criar leitores separados.

## Conclusão

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [tutorial de leitor de código de barras c# – ler códigos de barras Macro PDF417 passo a passo usando GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Gerar código de barras C# com Macro PDF417 – exemplo completo](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Como ler código de barras macro PDF417 em C# com Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)