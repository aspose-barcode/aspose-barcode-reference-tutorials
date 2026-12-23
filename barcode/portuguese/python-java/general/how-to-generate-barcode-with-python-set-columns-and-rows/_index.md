---
category: general
date: 2026-12-22
description: Aprenda a gerar códigos de barras em Python, definir colunas, definir
  linhas e salvar a imagem usando um gerador de códigos de barras.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator python
language: pt
lastmod: 2026-12-22
og_description: Como gerar código de barras em Python, configurar colunas e linhas
  e exportar como PNG com um gerador de código de barras.
og_image_alt: Python code generating a Databar Expanded Stacked barcode saved as PNG
og_title: Como gerar código de barras com Python – definir colunas e linhas
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  headline: How to generate barcode with Python, set columns and rows
  type: TechArticle
- description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  name: How to generate barcode with Python, set columns and rows
  steps:
  - name: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
    text: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
  - name: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
    text: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
  - name: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
    text: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
  - name: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
    text: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
  type: HowTo
tags:
- barcode
- python
- image generation
title: Como gerar código de barras com Python, definir colunas e linhas
url: /pt/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como gerar código de barras com Python, definir colunas e linhas

Se você precisa **gerar código de barras** em uma aplicação Python, este guia mostra o fluxo completo. Você verá como definir colunas, como definir linhas e como exportar o resultado como um arquivo PNG usando uma biblioteca popular de geração de códigos de barras.

Criar códigos de barras programaticamente elimina as etapas manuais de usar uma ferramenta de desktop e permite incorporar as imagens diretamente em relatórios, faturas ou aplicativos móveis. O exemplo abaixo usa o pacote `aspose-barcode`, que suporta o formato Databar Expanded Stacked, mas os conceitos se aplicam a qualquer biblioteca que exponha uma API no estilo `BarcodeGenerator`.

## Pré-requisitos

Antes de começar, certifique-se de que você tem:

* Python 3.8 ou mais recente instalado.
* Um ambiente compatível com pip (virtualenv, conda ou o interpretador do sistema).
* Acesso à internet para instalar o pacote `aspose-barcode` (ou qualquer outro gerador de códigos de barras que siga o mesmo padrão).

```bash
pip install aspose-barcode
```

> **Dica profissional:** Se você prefere uma implementação pura em Python, o pacote `python-barcode` também funciona, mas atualmente não suporta a simbologia Databar Expanded Stacked usada neste tutorial.

## Etapa 1: Importar a biblioteca e criar um gerador (gerar código de barras)

O primeiro passo é importar as classes necessárias e instanciar um `BarcodeGenerator`. O construtor recebe dois argumentos: o tipo de código de barras (`EncodeTypes.DatabarExpandedStacked`) e o texto que você deseja codificar.

```python
from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat

# Create a generator for a Databar Expanded Stacked barcode with the desired text
generator = BarCodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

*Por que isso importa:* Instanciar o gerador aloca o motor interno de renderização e o prepara para aceitar parâmetros de layout. Sem esse objeto você não pode modificar colunas ou linhas.

## Etapa 2: Configurar o layout do código de barras – definir 4 colunas e 3 linhas (definir colunas, definir linhas)

A maioria dos códigos de barras 2‑D expõe propriedades de layout, como o número de colunas e linhas. Na API Aspose, essas são acessadas através de `generator.parameters.barcode.data_bar`.

```python
# Set 4 columns
generator.parameters.barcode.data_bar.columns = 4

# Set 3 rows
generator.parameters.barcode.data_bar.rows = 3
```

*Por que você deve definir colunas e linhas:* O formato Databar Expanded Stacked pode codificar mais dados quando você aumenta seu tamanho de matriz. Ajustar colunas e linhas permite equilibrar a legibilidade com a quantidade de informação armazenada.

### Entendendo limites de colunas e linhas

* **Colunas máximas:** 9 (depende da versão da simbologia).
* **Linhas máximas:** 9.
* **Valores mínimos:** 1 coluna e 1 linha.

Se você solicitar um valor fora desses intervalos, a biblioteca lança um `ValueError`. Sempre valide a entrada do usuário antes de aplicá‑la.

## Etapa 3: Salvar o código de barras gerado como imagem PNG (barcode generator python)

Depois de configurar o layout, você pode renderizar o código de barras para um arquivo de imagem. O método `save` recebe o caminho de destino e o formato de imagem desejado.

```python
# Save the generated barcode as a PNG image
output_path = "output/DatabarExpandedStacked_4x3.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Por que PNG:* PNG preserva qualidade sem perdas, o que é essencial para scanners que dependem de bordas nítidas. Se precisar de um arquivo menor, pode mudar para `BarCodeImageFormat.Jpeg`, mas esteja ciente dos artefatos de compressão.

### Saída esperada

Abrir `DatabarExpandedStacked_4x3.png` mostrará um código de barras preto‑sobre‑branco de alto contraste com uma matriz 4 × 3. Escanear a imagem com um leitor de código de barras padrão deve retornar o texto original `"Databar Expanded Stacked long"`.

![Python barcode generator output showing Databar Expanded Stacked barcode](https://example.com/images/databar-expanded-stacked.png){.align-center alt="Saída do gerador de código de barras Python mostrando o código de barras Databar Expanded Stacked"}

## Script completo e executável

Juntando todas as peças, você obtém um único script que pode copiar, colar e executar:

```python
# -*- coding: utf-8 -*-
"""
How to generate barcode in Python, set columns and rows,
and save as PNG using Aspose.BarCode.
"""

from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    out_dir = "output"
    os.makedirs(out_dir, exist_ok=True)

    # Step 1: create the generator (how to generate barcode)
    generator = BarCodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Step 2: configure layout (how to set columns, how to set rows)
    generator.parameters.barcode.data_bar.columns = 4  # set 4 columns
    generator.parameters.barcode.data_bar.rows = 3     # set 3 rows

    # Step 3: save as PNG (barcode generator python)
    output_file = os.path.join(out_dir, "DatabarExpandedStacked_4x3.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"Barcode generated and saved to: {output_file}")

if __name__ == "__main__":
    main()
```

Executar o script produz o arquivo PNG descrito anteriormente. Você pode alterar os valores de `columns` e `rows` para experimentar diferentes tamanhos de matriz.

## Variações comuns e casos extremos

| Situação | O que mudar | Por quê |
|-----------|----------------|-----|
| **Simbologia diferente** | Substitua `EncodeTypes.DatabarExpandedStacked` por `EncodeTypes.QR` ou `EncodeTypes.Code128`. | Permite gerar códigos QR, Code‑128, etc., usando o mesmo padrão de gerador. |
| **Texto dinâmico** | Passe uma variável em vez da string fixa. | Útil ao codificar números de pedido, URLs ou IDs de usuário. |
| **Cores personalizadas** | Use `generator.parameters.barcode.back_color = Color.White` e `generator.parameters.barcode.fore_color = Color.Blue`. | Melhora a integração visual com as diretrizes da marca. |
| **Tratamento de erros** | Envolva o bloco de geração em `try/except` para capturar `ValueError` para números de coluna/linha inválidos. | Impede falhas quando a entrada do usuário está fora do intervalo. |

## Dicas para uso em produção

1. **Validar entrada** – nunca confie em dados externos para `columns` e `rows`. Certifique‑se de que estejam dentro do intervalo permitido.
2. **Cachear imagens geradas** – se o mesmo código de barras for solicitado repetidamente, armazene o PNG no disco ou na memória para evitar recomputação.
3. **Segurança de threads** – instâncias de `BarcodeGenerator` não são thread‑safe. Crie uma nova instância por requisição em um serviço web.
4. **Desempenho** – Renderizar um código de barras leva ~10‑30 ms em uma CPU moderna. Para processamento em lote, considere reutilizar um único gerador e atualizar apenas a propriedade `text`.

## Conclusão

Agora você sabe **gerar código de barras** em Python, como **definir colunas**, como **definir linhas** e como salvar o resultado com uma biblioteca **barcode generator python**. O script completo demonstra o fluxo de ponta a ponta — da instalação do pacote à produção de um arquivo PNG pronto para escaneamento.

Em seguida, explore tópicos relacionados como **como gerar códigos QR em Python**, **como incorporar códigos de barras em relatórios PDF**, ou **como criar códigos de barras sob demanda em uma API Flask**. Cada um desses se baseia nos mesmos passos fundamentais abordados aqui, permitindo que você amplie a solução com confiança.

Feliz codificação, e que suas leituras estejam sempre sem erros!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como gerar imagens de código de barras em Python usando Aspose.BarCode](/barcode/english/python-java/general/how-to-generate-barcode-images-in-python-using-aspose-barcod/)
- [Como salvar PNG a partir de um exemplo de gerador de código de barras em Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Como gerar imagem de QR Code em Python com Aspose.Barcode – Guia Completo](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}