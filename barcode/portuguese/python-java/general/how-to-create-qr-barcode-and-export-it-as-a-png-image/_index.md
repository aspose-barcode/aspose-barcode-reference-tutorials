---
category: general
date: 2026-11-30
description: Crie um código de barras QR em C# e salve-o como imagem PNG. Aprenda
  como gerar QR, gerar micro QR e criar imagem QR com Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: pt
lastmod: 2026-11-30
og_description: Crie código de barras QR em C# e salve‑o como uma imagem PNG. Siga
  este guia passo a passo para aprender como gerar QR, gerar micro QR e criar imagem
  QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Como criar código QR e exportá-lo como imagem PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Como criar código QR e exportá-lo como imagem PNG
url: /pt/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar código de barras QR e exportá‑lo como imagem PNG

Se você precisa **criar código de barras QR** em uma aplicação .NET, este guia mostra exatamente **como gerar códigos QR**, configurar uma versão **Micro QR** e **criar arquivos de imagem QR** que podem ser usados em relatórios, aplicativos móveis ou materiais impressos. A solução funciona com a versão mais recente do Aspose.BarCode for .NET (v23.9) e requer apenas algumas linhas de código C#.

Ao final deste tutorial, você terá um arquivo PNG pronto‑para‑uso que contém um Micro QR (M4) codificando o texto “ASPOSE”. A mesma abordagem funciona para qualquer string, qualquer versão QR e qualquer formato de imagem suportado.

## Pré‑requisitos

Antes de escrever o código, certifique‑se de que você tem:

| Requisito | Motivo |
|-----------|--------|
| .NET 6.0 SDK ou posterior | Fornece o runtime para projetos C#. |
| Visual Studio 2022 (ou qualquer IDE que suporte .NET) | Facilita a criação e depuração do projeto. |
| Pacote NuGet Aspose.BarCode for .NET | Disponibiliza a classe `BarcodeGenerator` usada no exemplo. |
| Permissão de gravação na pasta de destino | Necessária para que `qrGenerator.Save(...)` seja bem‑sucedido. |

Você pode adicionar o pacote NuGet com o seguinte comando CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Dica profissional:** Se você trabalha em um pipeline CI/CD, fixe a versão do pacote para evitar alterações inesperadas que quebrem a compilação.

## Etapa 1: Inicializar o gerador de código de barras QR

A primeira linha cria uma instância de `BarcodeGenerator` que sabe que deve produzir um código QR (`EncodeTypes.QR`) e que a carga codificada é a string `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Por que isso importa:**  
`EncodeTypes.QR` indica à biblioteca que deve usar a simbologia QR. Se você omitir esse argumento, o gerador retornará ao padrão (Code128), e a imagem resultante não será escaneável como QR.

## Etapa 2: Definir o tamanho do módulo (dimensão em pixels)

Um código QR é composto por módulos quadrados. A propriedade `XDimension` controla quantos pixels cada módulo ocupa. Definir como `4` gera um módulo de 4 × 4 pixels, equilibrando legibilidade na tela e tamanho do arquivo.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Por que isso importa:**  
Se o tamanho do módulo for muito pequeno (ex.: 1 pixel), o código pode ficar ilegível em telas de baixa resolução. Por outro lado, um módulo muito grande (ex.: 10 pixels) aumenta o tamanho da imagem sem trazer benefício prático.

## Etapa 3: Escolher a versão Micro QR necessária

Códigos Micro QR vêm em quatro versões (M1‑M4). A versão M4 pode armazenar até 35 caracteres numéricos ou 21 caracteres alfanuméricos, sendo ideal para identificadores curtos. A linha a seguir força o gerador a usar **Micro QR versão M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Por que isso importa:**  
Sem definir explicitamente a versão, a biblioteca escolhe a menor versão que cabe nos dados. Para layouts determinísticos—especialmente quando você precisa de uma contagem de módulos conhecida para alinhar com outros gráficos—especificar `VersionM4` garante as mesmas dimensões em todas as execuções.

## Etapa 4: Salvar o código de barras como imagem PNG

A etapa final grava o QR gerado no disco. PNG é sem perdas, preservando as bordas nítidas necessárias para a leitura confiável.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Importante:** Substitua `YOUR_DIRECTORY` por um caminho absoluto ou relativo que exista na máquina onde o código será executado. O método `Save` lançará uma `DirectoryNotFoundException` se a pasta não existir.

### Saída esperada

Depois que o programa for executado, você encontrará um arquivo chamado **QRVersionM4.png** na pasta de destino. Abrindo‑o em qualquer visualizador de imagens, verá um Micro QR (M4) limpo codificando a palavra “ASPOSE”. Escaneando a imagem com um leitor QR de smartphone, o texto retornado será o mesmo.

![Código QR gerado pelo Aspose.BarCode mostrando o texto “ASPOSE”. A imagem é salva como um arquivo PNG.](/images/qr-version-m4.png){: .center width="250"}

*Texto alternativo da imagem (para SEO e acessibilidade):* **Código de barras QR gerado com Aspose.BarCode mostrando como criar código de barras QR e salvá‑lo como imagem PNG**.

## Exemplo completo e executável

A seguir, um aplicativo de console autocontido que reúne as quatro etapas. Copie o código para um novo arquivo `Program.cs`, restaure os pacotes NuGet e execute.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Explicação do exemplo completo**

* As instruções `using` importam o namespace Aspose.BarCode.
* Todas as configurações são realizadas através da propriedade `Parameters`, que agrupa as definições específicas do código de barras.
* O método `Save` recebe dois argumentos: o nome do arquivo (incluindo caminho) e o formato de imagem desejado (`BarCodeImageFormat.Png`).

Ao executar o programa, ele exibe:

```
QR barcode saved to QRVersionM4.png
```

e cria o arquivo de imagem na mesma pasta do executável.

## Lidando com variações comuns

| Situação | O que mudar | Motivo |
|----------|-------------|--------|
| **Carga diferente** | Substitua `"ASPOSE"` por qualquer string UTF‑8 (ex.: `"https://example.com"`). | Códigos QR podem codificar URLs, informações de contato ou qualquer texto curto. |
| **Versão QR maior** | Defina `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (ou qualquer versão não‑Micro). | Necessário quando os dados excedem a capacidade do Micro QR. |
| **Resolução maior** | Aumente `XDimension.Pixels` para `6` ou `8`. | Útil para impressão em superfícies grandes, onde cada módulo deve ser claramente visível. |
| **Formato de imagem diferente** | Use `BarCodeImageFormat.Jpeg` ou `BarCodeImageFormat.Bmp`. | JPEG reduz o tamanho do arquivo para uso web, BMP pode ser exigido por sistemas legados. |
| **Fundo transparente** | Defina `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Permite que o QR seja colocado sobre elementos UI coloridos sem uma caixa branca. |

### Considerações de casos extremos

* **Permissões de diretório:** Se a aplicação for executada sob uma conta de serviço restrita, garanta que a pasta de destino conceda acesso de gravação.
* **Caracteres Unicode:** Aspose.BarCode suporta UTF‑8, mas alguns leitores mais antigos podem não lidar com certos scripts. Teste com o hardware de leitura pretendido.
* **Seleção automática de versão:** Quando você omite a configuração `QrVersion`, a biblioteca escolhe a menor versão que cabe nos dados. Isso é conveniente para dados dinâmicos, mas torna o tamanho final da imagem imprevisível.

## Boas práticas para código em produção

1. **Validar o comprimento da entrada** antes de atribuí‑la ao gerador. Se a string exceder a capacidade da versão escolhida, a biblioteca lançará uma exceção.
2. **Envolver a geração em um bloco `try/catch`** para expor erros significativos (ex.: falta de memória, caminho inválido).
3. **Cachear o gerador** se precisar produzir muitos QR codes com as mesmas configurações; apenas a string da carga precisa mudar.
4. **Descartar o gerador** ao terminar (ele implementa `IDisposable`) para liberar recursos nativos:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Conclusão

Agora você sabe como **criar código de barras QR**, controlar seu tamanho, selecionar uma versão **Micro QR** e **criar arquivos de imagem QR** em C#. Seguindo as quatro etapas—inicialização, dimensionamento dos módulos, seleção da versão e salvamento—você pode incorporar códigos QR onde sua aplicação precisar, desde anexos de e‑mail até sobreposições na tela.

Em seguida, explore tópicos relacionados, como **como gerar códigos QR** com diferentes níveis de correção de erro, inserir logotipos dentro dos símbolos QR ou gerar QR em lote a partir de uma lista CSV. Cada um desses aprofunda os fundamentos abordados aqui e pode ser implementado com a mesma API Aspose.BarCode.

Sinta‑se à vontade para experimentar módulos maiores, formatos alternativos ou fontes de dados dinâmicas. Se surgir alguma dúvida, a documentação do Aspose.BarCode e os fóruns da comunidade oferecem exemplos detalhados e dicas de solução de problemas. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Como criar imagem de código de barras com Aspose.Barcode – guia passo a passo](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Criar imagem de código de barras e salvar em formato PNG em C# com Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Como criar código de barras micro pdf417 e gerar PNG em C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}