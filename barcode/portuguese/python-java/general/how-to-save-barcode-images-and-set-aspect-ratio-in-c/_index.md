---
category: general
date: 2026-12-19
description: Aprenda como salvar imagens de códigos de barras em C# e como definir
  a proporção de aspecto para códigos de barras DataBar Stacked Omnidirectional com
  um exemplo completo e executável.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: pt
lastmod: 2026-12-19
og_description: Como salvar imagens de código de barras em C# e como definir a proporção
  de aspecto para códigos de barras DataBar Stacked Omnidirectional – um guia passo
  a passo com código completo.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Como salvar imagens de código de barras e definir a proporção de aspecto
  em C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Como salvar imagens de código de barras e definir a proporção de aspecto em
  C#
url: /pt/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como salvar imagens de código de barras e definir a proporção em C#

Se você precisa saber **como salvar códigos de barras** em C#, este guia mostra os passos exatos. Também abordaremos **como definir a proporção** para códigos de barras DataBar Stacked Omnidirectional, para que você possa controlar a densidade visual dos símbolos gerados. Ao final do tutorial você terá dois arquivos PNG — cada um com uma proporção diferente — salvos em uma pasta de sua escolha.

Este tutorial assume que você possui uma versão recente da biblioteca Aspose.BarCode for .NET e um entendimento básico de C#. Nenhum serviço externo é necessário; tudo é executado localmente. Você aprenderá a:

* Definir um diretório de saída de forma segura.
* Gerar um código de barras DataBar Stacked Omnidirectional com dados de exemplo.
* Ajustar a menor largura de barra (X‑Dimension) para renderização nítida.
* Alterar a **proporção** do símbolo DataBar.
* Salvar o código de barras como arquivos PNG usando o formato de imagem correto.

---

## Como salvar imagens de código de barras em C#

O primeiro passo é preparar o ambiente para salvar arquivos. O código abaixo cria a pasta de saída caso ela ainda não exista e, em seguida, inicializa o gerador de código de barras.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Por que isso é importante:**  
*Criar a pasta programaticamente* evita `FileNotFoundException` quando você chama `Save`. A configuração `XDimension` controla a largura mínima da barra, o que influencia diretamente a legibilidade da imagem salva.

---

## Como definir a proporção para códigos de barras DataBar

A simbologia DataBar permite controlar a relação altura‑largura através da propriedade **AspectRatio**. Alterar esse valor muda a aparência “alta” do código de barras sem afetar os dados codificados.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Por que você deve definir a proporção:**  
A proporção padrão pode gerar um código de barras que parece muito comprimido para certos scanners ou processos de impressão. Ao ajustar a proporção, você pode:

* Aumentar o espaço vertical para melhor tolerância do scanner (`AspectRatio = 30`).
* Reduzir o espaço vertical quando precisar de um rótulo compacto (`AspectRatio = 15`).

**Dica para casos extremos:** Valores fora da faixa 10–40 podem causar distorção ou erros de renderização. Sempre teste a imagem gerada com o scanner alvo.

---

## Exemplo completo, executável

Abaixo está o programa completo que você pode copiar, colar e executar. Ele inclui todas as diretivas `using` necessárias, manipulação de pastas, configuração do código de barras e lógica de salvamento.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Saída esperada**

Executar o programa cria dois arquivos PNG em `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – um código de barras relativamente compacto.
* `DatabarAspectRatio30.png` – um código de barras mais alto com mais preenchimento vertical.

Ambos os arquivos contêm os mesmos dados codificados `(01)12345678901231` e podem ser lidos por qualquer leitor compatível com DataBar.

---

## Armadilhas comuns e dicas práticas

| Problema | Como evitar / corrigir |
|----------|------------------------|
| **A pasta de saída não existe** | Use `Directory.CreateDirectory` como mostrado; ele é idempotente. |
| **Permissões de gravação insuficientes** | Salve em um local gravável pelo usuário (por exemplo, Desktop ou `Environment.SpecialFolder.MyDocuments`). |
| **Formato de imagem incorreto** | `BarCodeImageFormat.Png` produz imagens sem perdas; troque para `Jpeg` somente se o tamanho do arquivo for uma preocupação. |
| **Proporção fora do intervalo** | Mantenha o valor entre 10 e 40; teste com seu scanner para encontrar a proporção ideal. |
| **Código de barras aparece borrado** | Aumente `XDimension.Pixels` (por exemplo, para 3 ou 4) para maior resolução, especialmente para mídia impressa. |

---

## Conclusão

Agora você sabe **como salvar imagens de código de barras** em C# e **como definir a proporção** para símbolos DataBar Stacked Omnidirectional. O exemplo completo demonstra a preparação da pasta, criação do código de barras, manipulação da proporção e salvamento do arquivo — tudo em um único programa autônomo.

A partir daqui você pode explorar:

* Gerar outros tipos de código de barras (`EncodeTypes.QR`, `EncodeTypes.Code128`, etc.).
* Exportar para formatos adicionais (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Ajustar dinamicamente `XDimension` com base na resolução de saída.
* Integrar as imagens geradas em PDFs ou relatórios.

Sinta-se à vontade para experimentar diferentes proporções e formatos de imagem para atender aos requisitos de leitura do seu projeto. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como gerar imagem de código de barras em C# com DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [Como criar imagem de código de barras e ajustar sua proporção em C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [Como salvar imagens de código de barras em C# usando a API BarcodeGenerator](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}