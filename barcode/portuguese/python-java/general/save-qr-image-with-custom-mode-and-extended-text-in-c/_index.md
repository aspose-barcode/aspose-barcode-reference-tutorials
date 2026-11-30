---
category: general
date: 2026-11-30
description: Salvar imagem QR em C# definindo o modo QR, personalizando o código de
  barras e criando um QR code estendido com texto UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: pt
lastmod: 2026-11-30
og_description: Salve a imagem QR em C# definindo o modo QR, personalizando o código
  de barras e adicionando texto UTF‑8 para criar um QR code estendido.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Salvar imagem QR com modo personalizado em C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Salvar imagem QR com modo personalizado e texto estendido em C#
url: /pt/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Salvar imagem QR com modo personalizado e texto estendido em C#

Se você precisa **salvar imagem QR** controlando o modo de codificação, este guia mostra exatamente como fazer isso. Você aprenderá como definir o modo QR, personalizar a aparência do código de barras e criar um código QR estendido que combina vários conjuntos de caracteres — incluindo texto UTF‑8.

Gerar um código QR que contém diferentes codificações é útil quando você deseja incorporar dados multilíngues em um único símbolo. O exemplo abaixo usa a biblioteca Aspose.BarCode for .NET, mas os conceitos se aplicam a qualquer API de geração de QR que suporte texto estendido.

## Salvar imagem QR – guia passo a passo

As seções a seguir orientam você através de cada ação necessária. Cada trecho de código está completo e pronto para ser executado.

### Pré-requisitos

- .NET 6.0 ou posterior (o exemplo tem como alvo .NET 6)
- Pacote NuGet Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- Uma IDE ou editor de sua escolha (Visual Studio, VS Code, Rider, etc.)

### Código-fonte completo

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**O que o programa faz**

1. Criar um construtor para texto de código QR estendido – o `QrExtCodetextBuilder` permite concatenar múltiplos segmentos ECI (Extended Channel Interpretations).
2. Adicionar ECIs para Windows‑1251, UTF‑8 e UTF‑16BE, mostrando exatamente **como adicionar UTF8** texto junto a outras codificações.
3. Anexar texto simples (`"!!!"`) que não necessita de marcador ECI.
4. Instanciar `BarcodeGenerator` com `EncodeTypes.QR` e o texto de código combinado.
5. Definir o modo de codificação QR para `ExtendedCodetext`, respondendo **como definir o modo QR**.
6. Personalizar o código de barras – tamanho de pixel e texto exibido legível ilustram **como personalizar QR**.
7. Salvar a imagem QR como um arquivo PNG, atendendo ao objetivo principal de **salvar imagem QR**.

### Como definir o modo QR para texto estendido

A especificação QR define vários modos de codificação (Numérico, Alfanumérico, Byte, Kanji). Quando você precisa misturar conjuntos de caracteres, deve habilitar o modo **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Definir esta propriedade informa ao gerador para respeitar os marcadores ECI que você adicionou com `QrExtCodetextBuilder`. Sem este modo, a biblioteca trataria toda a string como uma única sequência de bytes, perdendo o layout multilíngue pretendido.

### Como personalizar a aparência do QR

Personalizar um código QR é mais do que apenas mudar seu tamanho. Você pode controlar:

| Propriedade                              | Efeito |
|------------------------------------------|--------|
| `XDimension.Pixels`                      | Largura de um único módulo QR (pixel) |
| `CodeTextParameters.TwoDDisplayText`     | Texto exibido sob o símbolo QR |
| `BarCodeColor` (optional)                | Cor de primeiro plano das barras |
| `BackgroundColor` (optional)             | Cor de preenchimento de fundo |

Exemplo do código:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Essas configurações fornecem um código QR que é ao mesmo tempo escaneável e esteticamente alinhado com sua interface.

### Criar código QR estendido com múltiplas codificações

O `QrExtCodetextBuilder` abstrai a sintaxe ECI de baixo nível. Cada chamada a `AddECICodetext` cria um segmento:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – útil para scripts cirílicos.
- **UTF‑8** – cobre a maioria das línguas modernas, por isso você frequentemente pergunta **como adicionar UTF8**.
- **UTF‑16BE** – necessário para certos caracteres do Leste Asiático.

Quando `GetExtendedCodetext()` é chamado, o construtor retorna uma única string que contém os marcadores ECI apropriados. O gerador QR então incorpora cada segmento exatamente como você definiu.

### Como adicionar texto UTF‑8 a um código QR

Adicionar UTF‑8 é uma única linha:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Como o gerador QR já está no modo **ExtendedCodetext**, o segmento UTF‑8 é codificado usando o identificador ECI correto (26). Isso garante que leitores que entendem ECIs decodifiquem o texto corretamente.

### Verificar se a imagem foi salva

Após executar o programa, você deve ver um arquivo chamado `QrEncodeModeExtendedCodetext.png` no diretório de execução. Abrir o arquivo revela um símbolo QR com três blocos de texto distintos codificados dentro dele. Escanear o código com um leitor QR moderno exibe:

```
Aspose
常に先
を行く!!!
```

Se o arquivo estiver ausente, verifique novamente se a aplicação tem permissão de escrita na pasta de destino.

## Armadilhas comuns e dicas profissionais

- **Não se esqueça de definir `QrEncodeMode`** – sem isso, os marcadores ECI são ignorados e o QR se torna um fluxo de bytes simples.
- **O tamanho do pixel importa** – um valor menor que 2 px pode tornar o símbolo ilegível em telas de baixa resolução.
- **UTF‑8 vs UTF‑16** – escolha UTF‑8 a menos que você tenha um requisito específico para UTF‑16, pois UTF‑8 produz um símbolo QR menor.
- **Teste** – sempre teste o código QR gerado com pelo menos dois aplicativos de leitura diferentes (por exemplo, Câmera Android, ZXing) para confirmar que todos os segmentos ECI são interpretados corretamente.

## Conclusão

Agora você sabe como **salvar imagem QR** controlando o modo QR, personalizando propriedades visuais e construindo um **código QR estendido** que combina várias codificações de caracteres — incluindo **como adicionar UTF8** texto. O exemplo completo demonstra cada passo, desde a construção do texto estendido até a persistência do arquivo PNG final.

A partir daqui você pode explorar:

- Adicionar níveis de correção de erro (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Incorporar logotipos ou imagens dentro do símbolo QR
- Gerar outros códigos de barras 2‑D (DataMatrix, Aztec) com técnicas de texto estendido semelhantes

Sinta-se à vontade para experimentar diferentes ECIs, tamanhos de módulo e cores para combinar com a identidade visual da sua aplicação. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como salvar código de barras como imagem – guia completo C#](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Criar imagem de código de barras e salvar em formato PNG em C# com Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Como gerar imagem de código QR em Python com Aspose.Barcode – Guia completo](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}