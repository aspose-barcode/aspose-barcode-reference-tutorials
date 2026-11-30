---
category: general
date: 2026-11-30
description: O tutorial do gerador de código de barras QR bytes mostra como codificar
  dados brutos e personalizar o tamanho do QR code usando Aspose.BarCode em C#. Aprenda
  passo a passo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: pt
lastmod: 2026-11-30
og_description: O tutorial de geração de código de barras QR bytes explica como codificar
  bytes brutos e personalizar o tamanho do QR code com Aspose.BarCode. Siga o exemplo
  completo em C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Gerador de código de barras QR em bytes no C# – guia completo
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Como usar bytes QR do gerador de código de barras em C#
url: /pt/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como usar o gerador de código de barras QR bytes em C#

Se você precisa trabalhar com dados brutos de bytes em um código de barras QR, a abordagem **barcode generator QR bytes** permite codificar exatamente o que você fornece. Este tutorial orienta você na criação de um código QR a partir de um array de bytes e na **personalização do tamanho do código QR** em C#.

Você aprenderá como preparar a carga útil de bytes, configurar o gerador, ajustar as dimensões dos módulos e salvar o resultado como uma imagem. O guia assume que você tem a biblioteca Aspose.BarCode for .NET instalada e um entendimento básico da sintaxe C#.

## O que você precisará

- .NET 6.0 ou posterior (o código também funciona com .NET Framework 4.6+)
- Aspose.BarCode for .NET (pacote NuGet `Aspose.BarCode`)
- Qualquer IDE que suporte C# (Visual Studio, Rider, VS Code, etc.)

Ter esses pré-requisitos garante que o exemplo compile sem configuração adicional.

## Como usar o gerador de código de barras QR bytes em C#

Abaixo está um programa completo e executável que demonstra o fluxo de trabalho **barcode generator QR bytes** e mostra como **personalizar o tamanho do código QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Explicação de cada passo

1. **Definir bytes brutos** – O array `rawBytes` contém os valores de byte exatos que você deseja que o código QR represente. Usar o modo *bytes* garante que nenhuma conversão de conjunto de caracteres altere os dados.

2. **Converter para uma string** – Aspose.BarCode espera uma entrada do tipo `string`. O loop `StringBuilder` converte cada byte para um `char` e constrói a string sem mudar os valores subjacentes.

3. **Instanciar `BarcodeGenerator`** – O construtor recebe `EncodeTypes.QR` para indicar um código de barras QR e a string `dataToEncode`.

4. **Personalizar o tamanho do código QR** – `XDimension.Pixels` controla quantos pixels cada módulo QR ocupa. Aumentar esse valor torna o código QR maior e mais fácil de escanear em telas de baixa resolução. O padrão é 2 pixels; definir para 4 pixels duplica o tamanho geral.

5. **Definir o modo de codificação para Bytes** – `QrEncodeMode.Bytes` indica ao gerador que trate a entrada como bytes brutos, em vez de tentar interpretá‑la como texto ou dados numéricos.

6. **Adicionar um rótulo** – `TwoDDisplayText` coloca uma legenda legível por humanos abaixo do símbolo QR, o que pode ser útil para depuração ou interfaces de usuário.

7. **Salvar como PNG** – O método `Save` grava o código QR em um arquivo. Você pode mudar o formato para `Jpeg`, `Bmp` ou `Svg` usando um valor diferente de `BarCodeImageFormat`.

#### Saída esperada

Executar o programa cria um arquivo chamado **QrEncodeModeBytes.png** na pasta de saída do projeto. A imagem contém um código QR que, ao ser escaneado, produz a sequência original de bytes. A legenda “Bytes mode” aparece abaixo do símbolo.

![exemplo de barcode generator QR bytes](images/qr-example.png){: .align-center alt="exemplo de barcode generator QR bytes"}

## Personalizar o tamanho do código QR com XDimension

O tamanho de um código QR é determinado por dois fatores:

| Fator                         | Como ajustar                                 |
|--------------------------------|-----------------------------------------------|
| **Tamanho de pixel do módulo**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Dimensões gerais da imagem**  | Use `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optional) |

Aumentar `Pixels` do padrão **2** para **4** (conforme mostrado no exemplo) duplica a largura e a altura da matriz QR. Se precisar de um código QR que se ajuste a uma área de impressão específica, experimente valores entre **2** e **10**. Valores maiores melhoram a legibilidade em telas, mas aumentam o tamanho do arquivo.

**Dica profissional:** Quando você planeja incorporar o código QR em um PDF ou imprimi‑lo em uma etiqueta, defina `Pixels` para um valor que corresponda ao DPI alvo. Para impressão a 300 DPI, um tamanho de pixel de **6** ou **8** geralmente produz resultados nítidos.

## Lidar com casos de borda e perguntas comuns

- **E se o array de bytes estiver vazio?**  
  O gerador produzirá um código QR que codifica uma string vazia. Os scanners não retornam dados, o que é um resultado válido. Você pode querer validar a entrada antes de criar o código de barras.

- **Posso combinar bytes com texto?**  
  Códigos QR suportam modos mistos, mas quando você define `QrEncodeMode.Bytes`, a biblioteca trata toda a carga útil como bytes brutos. Para misturar, mantenha o modo em `Auto` e deixe a biblioteca decidir.

- **Como altero o nível de correção de erro?**  
  Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (ou `Medium`, `Quartile`, `Low`). Níveis de correção mais altos aumentam a resistência a danos, mas reduzem a capacidade de dados.

- **O formato PNG é obrigatório?**  
  Não. Substitua `BarCodeImageFormat.Png` por `Jpeg`, `Bmp` ou `Svg` dependendo dos seus requisitos posteriores.

## Listagem completa do código-fonte

Para conveniência, aqui está o programa inteiro em um bloco. Copie‑o para um novo projeto de console, adicione o pacote NuGet Aspose.BarCode e execute.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Conclusão

Agora você tem uma solução completa de **barcode generator QR bytes** que codifica dados brutos de bytes e permite **personalizar o tamanho do código QR** através da propriedade `XDimension.Pixels`. Ajustando o tamanho dos pixels e, opcionalmente, o nível de correção de erro, você pode gerar códigos QR que atendem aos requisitos visuais e

## O que você deve aprender a seguir?

As tutoriais a seguir cobrem tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como codificar bytes Aztec usando Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Como usar a geração de código de barras Aspose para personalizar o tamanho do código de barras em C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Tutorial do gerador de código de barras: criar e personalizar códigos de barras](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}