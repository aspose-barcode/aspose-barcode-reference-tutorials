---
category: general
date: 2026-11-30
description: Aprenda a criar código de barras QR, gerar imagem de código QR e habilitar
  a codificação ECI em C#. Guia passo a passo com código‑fonte completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: pt
lastmod: 2026-11-30
og_description: Crie código de barras QR em C# com este tutorial completo. Aprenda
  a gerar a imagem do código QR, habilitar a codificação ECI e exportar o resultado.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Criar código de barras QR em C# – guia completo para gerar e exportar imagens
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Como criar código de barras QR e exportá-lo como imagem em C#
url: /pt/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar código de barras QR e exportá-lo como imagem em C#

Se você precisa **create QR barcode** para uma campanha de marketing, sistema de inventário ou fluxo de autenticação, este guia mostra exatamente como fazer isso. Vamos percorrer a geração de uma imagem de código QR, habilitar ECI para caracteres UTF‑8 e exportar o resultado para um arquivo PNG — tudo com a classe **BarcodeGenerator** da biblioteca Aspose.BarCode.

Você concluirá o tutorial com um programa C# pronto‑para‑executar que produz uma imagem QR nítida que pode ser incorporada em uma página web, impressa em um rótulo ou enviada por e‑mail. As etapas também cobrem **how to enable ECI**, um requisito comum quando a carga útil do QR contém texto não‑ASCII.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 ou posterior (o código também funciona com .NET Framework 4.7+)
* Visual Studio 2022 ou qualquer IDE C#
* O pacote NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Nenhuma configuração adicional é necessária; a biblioteca lida com a codificação QR pronta para uso.

## Etapa 1: Criar gerador de código de barras QR – o núcleo de **create qr barcode**

A primeira operação é instanciar `BarcodeGenerator` com o tipo `EncodeTypes.QR` e o texto que você deseja codificar.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Por que esta etapa?*  
`BarcodeGenerator` é o ponto de entrada para todas as tarefas de criação de códigos de barras. Ao passar `EncodeTypes.QR`, você indica à biblioteca que ela deve construir uma matriz QR, e o segundo argumento fornece a carga útil. Esta é a parte essencial de **create QR barcode**.

## Etapa 2: Definir o tamanho do módulo – melhora a legibilidade ao **generate QR code image**

Um código QR consiste em pequenos quadrados chamados módulos. Ajustar a dimensão em pixels (`XDimension.Pixels`) controla o quão grande cada módulo aparece na imagem final.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Um valor de `4` pixels por módulo gera uma imagem de 200 × 200 pixels para uma carga útil curta típica, o que equilibra o tamanho do arquivo e a confiabilidade da leitura. Você pode aumentar o valor para impressões maiores ou diminuí‑lo para exibição compacta na tela.

## Etapa 3: Habilitar codificação ECI – a resposta para **how to enable eci**

ECI (Extended Channel Interpretation) informa ao scanner QR que os dados usam um conjunto de caracteres específico, como UTF‑8. Isso é crucial quando sua carga útil inclui caracteres acentuados, emojis ou quaisquer símbolos não‑ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Por que habilitar ECI?*  
Sem ECI, o leitor QR assume ISO‑8859‑1, o que pode corromper texto multilíngue. Definir `QrEncodeMode` como `ECIEncoding` e selecionar `UTF8` garante que os bytes codificados correspondam à string original.

## Etapa 4: Salvar a imagem do código QR – a peça final para **how to export qr**

Depois de configurar o gerador, você simplesmente chama `Save`. O método aceita um caminho de arquivo e um enum de formato de imagem.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

O formato PNG preserva bordas nítidas, que os scanners preferem. O arquivo `QrEncodeModeECIEncoding.png` aparecerá na pasta de saída do projeto (geralmente `bin\Debug\net6.0`).

## Exemplo completo – de **create qr barcode** a uma imagem pronta‑para‑uso

Juntando todas as peças, aqui está o programa completo e autocontido:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Saída esperada

Executar o programa cria `UnicodeQr.png`. Abrir o arquivo mostra uma matriz QR padrão que, ao ser escaneada com um smartphone, decodifica para:

```
Пример текста с Unicode 🚀
```

Como nós **enabled ECI**, o scanner exibe corretamente os caracteres cirílicos e o emoji de foguete.

## Como gerar imagem de código QR em diferentes formatos

Se você precisar de JPEG, BMP ou SVG em vez de PNG, basta mudar o argumento `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Todos os formatos preservam as mesmas configurações de codificação, portanto **how to generate QR** permanece consistente entre os tipos de imagem.

## Como exportar QR para aplicações web

APIs web frequentemente retornam a imagem QR como um array de bytes. Você pode adaptar o código anterior da seguinte forma:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Este trecho responde **how to export QR** de um endpoint do lado do servidor sem tocar no sistema de arquivos.

## Armadilhas comuns e boas práticas

| Problema | Por que acontece | Solução |
|----------|------------------|--------|
| Scanners retornam texto corrompido | ECI não habilitado quando a carga contém Unicode | Defina `QrEncodeMode = ECIEncoding` e `QrECIEncoding = UTF8` |
| Imagem aparece borrada após redimensionamento | Valor baixo de `XDimension.Pixels` | Aumente a dimensão em pixels (ex.: `6` ou `8`) antes de salvar |
| Caminho do arquivo lança `UnauthorizedAccessException` | Tentativa de gravar fora do diretório gravável do aplicativo | Use um caminho relativo ou a pasta `%TEMP%` |
| Tamanho do arquivo PNG é grande | Tamanho de módulo alto + sem compressão | Use `BarCodeImageFormat.Jpeg` para compressão com perdas, ou reduza `XDimension` |

### Dica profissional

Quando você **create QR barcode** para impressão em mídia física, gere um formato vetorial (`Svg`) e deixe a impressora lidar com a rasterização. Imagens vetoriais escalam sem perder nitidez, garantindo que o QR permaneça escaneável em qualquer tamanho.

## Próximos passos

* **Generate QR code image** com cores personalizadas (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Adicione um logotipo no centro do QR usando `generator.Parameters.Barcode.QR.QrLogo`.
* Explore outros tipos de código de barras (DataMatrix, PDF417) usando a mesma classe `BarcodeGenerator`.

Ao dominar **create QR barcode**, **generate QR code image**, **how to enable ECI** e **how to export QR**, você pode incorporar códigos QR robustos e multilíngues em qualquer aplicação .NET.

---

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como gerar imagem de código QR em Python com Aspose.Barcode – Guia completo](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Como gerar código QR em Java usando a biblioteca Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [Como criar imagem de código de barras PDF417 em C# – guia completo](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}