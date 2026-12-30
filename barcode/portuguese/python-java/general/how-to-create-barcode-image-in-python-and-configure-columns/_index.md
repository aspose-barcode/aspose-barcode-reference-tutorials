---
category: general
date: 2026-12-30
description: Crie imagem de código de barras em Python rapidamente — gere um código
  de barras Databar Expanded Stacked com colunas personalizadas, adicione texto e
  aprenda como salvar o código de barras como PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: pt
lastmod: 2026-12-30
og_description: Crie imagem de código de barras em Python com este tutorial. Aprenda
  a gerar código de barras com texto, configurar colunas e salvar o código de barras
  como PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Crie imagem de código de barras em Python – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Como criar imagem de código de barras em Python e configurar colunas
url: /pt/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Como criar imagem de código de barras em Python e configurar colunas

Se você precisa **criar arquivos de imagem de código de barras** a partir de código Python, este guia mostra exatamente como fazer. Geraremos um código de barras Databar Expanded Stacked que inclui texto personalizado, configuraremos o número de colunas e, em seguida, salvaremos o resultado como um arquivo PNG.  

Muitos desenvolvedores se perguntam como **gerar código de barras com texto** enquanto controlam detalhes de layout, como a contagem de colunas. Este tutorial responde a essa pergunta e fornece um exemplo pronto‑para‑executar.

Você percorrerá cada passo, desde a instalação da biblioteca necessária até a personalização dos parâmetros do código de barras e, finalmente, a gravação da imagem no disco. Nenhuma documentação externa é necessária — basta copiar o código, executá‑lo e você terá uma imagem de código de barras que pode ser incorporada em relatórios, etiquetas ou páginas web.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* Python 3.8+ instalado.  
* Acesso ao pacote `python-barcode` ou a qualquer SDK de código de barras que exponha uma classe `BarcodeGenerator` (o exemplo usa uma API hipotética no estilo `aspose.barcode`, mas os conceitos se aplicam à maioria das bibliotecas).  
* Permissão de gravação no diretório onde pretende salvar a imagem.

Se ainda não instalou a biblioteca, execute:

```bash
pip install aspose-barcode
```

> **Dica profissional:** Use um ambiente virtual (`python -m venv venv`) para manter as dependências isoladas.

## Etapa 1: Importar as classes de código de barras e criar o gerador

A primeira coisa que você deve fazer para **criar arquivos de imagem de código de barras** é instanciar um objeto gerador com a simbologia desejada e o texto que deseja codificar.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Por que esta etapa importa*: O `BarcodeGenerator` une o tipo de código de barras (`EncodeTypes.DatabarExpandedStacked`) ao texto legível por humanos. Se você omitir o argumento de texto, a imagem gerada ficará vazia ou conterá dados padrão, o que anula o objetivo de **gerar código de barras com texto**.

## Etapa 2: Como configurar colunas para o código de barras

Por padrão, o formato Databar Expanded Stacked usa uma única coluna. Para ajustar a densidade visual, você pode definir a propriedade `columns` no grupo de parâmetros `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Entendendo a configuração de colunas

* **O que faz:** Aumentar a contagem de colunas espalha os dados codificados por mais fatias verticais, tornando o código de barras mais largo, mas mais fácil de ser lido por scanners quando impresso em tamanhos maiores.  
* **Quando usar:** Se sua etiqueta tem espaço horizontal suficiente ou se você precisa de maior confiabilidade de leitura, configurar colunas é recomendado.  
* **Caso extremo:** Definir `columns` para um valor fora do intervalo permitido (geralmente 1‑4) gera uma exceção. Sempre valide o valor se ele vier de entrada do usuário.

## Etapa 3: Como salvar o código de barras como um arquivo de imagem

Agora que o gerador está totalmente configurado, você pode **salvar a saída do código de barras** em um arquivo PNG (ou qualquer formato suportado). O método `save` recebe o caminho de destino e a enumeração do formato de imagem.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Por que isso importa*: A operação `save` grava a representação rasterizada no disco, permitindo que você incorpore o arquivo em PDFs, páginas HTML ou imprima‑o diretamente. Usar `BarCodeImageFormat.PNG` garante compressão sem perdas e ampla compatibilidade.

### Saída esperada

Executar as três etapas acima produz um arquivo chamado `DatabarExpandedCols4.png`. Abrir o arquivo mostra uma **imagem de código de barras** semelhante à ilustração abaixo:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Código de barras Databar Expanded Stacked gerado em Python com 4 colunas salvo como PNG"}

A imagem contém o texto codificado “Databar Expanded Stacked long” abaixo das barras, confirmando que **geramos código de barras com texto** com sucesso.

## Exemplo completo, executável

Juntando tudo, aqui está um script autocontido que você pode copiar‑colar em `create_barcode.py` e executar:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Executar este script produz o mesmo arquivo PNG descrito anteriormente. Sinta‑se à vontade para alterar o valor de `columns`, o enum `EncodeTypes` ou a string de texto para atender ao seu caso de uso.

## Perguntas frequentes e solução de problemas

| Pergunta | Resposta |
|----------|----------|
| **Posso gerar outros tipos de código de barras?** | Sim. Substitua `EncodeTypes.DatabarExpandedStacked` por qualquer valor de enum suportado, como `EncodeTypes.Code128` ou `EncodeTypes.QR`. |
| **E se o diretório não existir?** | O método `save` lança um `FileNotFoundError`. Crie o diretório primeiro (`os.makedirs(output_dir, exist_ok=True)`). |
| **Como mudar o formato da imagem?** | Passe um valor diferente de `BarCodeImageFormat`, por exemplo, `BarCodeImageFormat.JPEG` ou `BarCodeImageFormat.BMP`. |
| **Existe uma forma de definir a resolução da imagem?** | Sim. Ajuste `generator.parameters.image.resolution` antes de chamar `save`. |
| **E se eu precisar incorporar o código de barras em um PDF?** | Gere o PNG primeiro, depois use uma biblioteca PDF (como `reportlab`) para inserir a imagem. |

## Dicas para uso em produção

* **Validar entrada** – sempre higienize o texto passado ao gerador para evitar ataques de injeção se a origem for controlada pelo usuário.  
* **Cachear imagens geradas** – se o mesmo código de barras for solicitado repetidamente, armazene o PNG e sirva‑o a partir do disco ou de um CDN.  
* **Processamento em lote** – envolva a lógica de criação em um loop para gerar múltiplos códigos de barras em uma única execução, reutilizando uma única instância de `BarcodeGenerator` para melhorar o desempenho.

## Conclusão

Agora você sabe como **criar arquivos de imagem de código de barras** em Python, **gerar código de barras com texto**, **configurar colunas** e **salvar o código de barras** como PNG. Seguindo o processo de três etapas — inicializar o gerador, ajustar a contagem de colunas e gravar a imagem — você pode incorporar códigos de barras em qualquer fluxo de trabalho baseado em Python, desde sistemas de inventário até geração automática de relatórios.

Pronto para explorar mais? Experimente gerar códigos QR, ajustar cores ou integrar a saída diretamente em um PDF usando `reportlab`. Cada uma dessas extensões se baseia nos mesmos fundamentos abordados aqui, garantindo uma curva de aprendizado suave.

Boa codificação!
## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to create barcode image in Python with Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [How to create QR barcode and export it as a PNG image](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [How to create postal barcode image with Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)