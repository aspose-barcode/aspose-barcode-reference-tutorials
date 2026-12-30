---
category: general
date: 2026-12-30
description: Crie imagem de código de barras em Python rapidamente. Aprenda como gerar
  código de barras com um gerador de códigos de barras em Python e salvá‑lo como PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: pt
lastmod: 2026-12-30
og_description: Crie imagem de código de barras em Python com este tutorial completo.
  Aprenda como gerar código de barras, configurar linhas e colunas e salvar como PNG.
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: Criar imagem de código de barras em Python – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: Criar imagem de código de barras em Python usando um gerador de códigos de
  barras
url: /pt/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# Criar imagem de código de barras em Python usando um gerador de códigos de barras

Se você precisa **criar imagem de código de barras** em Python, este guia mostra os passos exatos. Você verá como **gerar código de barras** com um gerador de códigos de barras em Python, configurar o layout e gravar o resultado em um arquivo PNG.

Gerar códigos de barras é comum ao construir sistemas de inventário, plataformas de bilhetagem ou qualquer aplicação que precise de identificadores legíveis por máquina. Neste tutorial você aprenderá a:

* Instalar a biblioteca necessária.
* Inicializar um gerador de código de barras para a simbologia Databar Expanded Stacked.
* Definir um layout personalizado de 3 linhas × 5 colunas.
* Salvar a **imagem de código de barras** final como um arquivo PNG.

Nenhuma experiência prévia com a biblioteca é necessária — apenas uma instalação funcional do Python 3.

## Instalar e importar bibliotecas necessárias

Antes de escrever qualquer código, adicione a biblioteca que fornece `BarcodeGenerator`. A escolha mais popular é **Aspose.BarCode for Python via .NET** (os exemplos abaixo usam o pacote `aspose.barcode`). Instale-a com `pip`:

```bash
pip install aspose-barcode
```

Agora importe os símbolos que você precisará:

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*Por que esta importação importa*: `BarcodeGenerator` cria o objeto de código de barras, `EncodeTypes` seleciona a simbologia e `BarCodeImageFormat` informa à biblioteca qual formato de imagem gravar.

## Criar imagem de código de barras com gerador de códigos de barras em Python

O primeiro passo funcional é instanciar o gerador com a simbologia desejada e o texto que você deseja codificar. Neste exemplo usamos o tipo **Databar Expanded Stacked**, que funciona bem para sequências numéricas longas.

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

A constante `EncodeTypes.DatabarExpandedStacked` indica ao motor que produza um código de barras empilhado que pode conter mais dados do que uma versão linear simples. O segundo argumento é o texto legível por humanos que será codificado.

## Ajustar linhas e colunas para o layout do código de barras

Um código de barras empilhado pode ser organizado em uma grade. Controlar linhas e colunas permite ajustar a imagem a um espaço específico em uma etiqueta ou componente de UI.

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

Definir `rows = 3` e `columns = 5` cria uma matriz 3 × 5 de sub‑barras. Se precisar de uma forma diferente, basta alterar essas duas propriedades. A biblioteca valida a combinação, portanto você receberá uma exceção informativa se o layout não for suportado.

## Salvar o código de barras como imagem PNG

Finalmente, grave a imagem gerada no disco. PNG é sem perdas e amplamente suportado, tornando‑o ideal para processamento posterior (por exemplo, incorporação em PDFs ou envio via HTTP).

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

Depois que o script terminar, você encontrará um arquivo chamado `DatabarExpandedRows3Cols5.png` na pasta que especificou. Abrir o arquivo mostra um código de barras nítido e de alto contraste pronto para leitura.

### Saída esperada

Executar o script completo produz uma linha no console semelhante a:

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

E o arquivo PNG se parece com isto (ilustração conceitual):

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

As dimensões exatas em pixels dependem do DPI padrão da biblioteca (geralmente 300 dpi). Você pode alterar o DPI via `barcode_generator.save(..., resolution=200)` se precisar de um arquivo menor.

## Como gerar código de barras com simbologias alternativas

O mesmo padrão funciona para qualquer simbologia suportada pelo Aspose.BarCode. Substitua `EncodeTypes.DatabarExpandedStacked` por outra constante, como `EncodeTypes.QR` para códigos QR ou `EncodeTypes.Code128` para códigos de barras lineares clássicos.

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**Dica**: Ao mudar de simbologia, as propriedades de layout (`rows`, `columns`) podem não se aplicar. Sempre consulte a documentação da API para o tipo específico que escolher.

## Armadilhas comuns e solução de problemas

| Sintoma | Causa provável | Correção |
|--------|--------------|-----|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | Usando uma versão desatualizada do `aspose-barcode`. | Atualize com `pip install --upgrade aspose-barcode`. |
| Imagem salva está em branco ou totalmente branca | A string de texto excede a capacidade da simbologia escolhida. | Encurte os dados ou escolha uma simbologia com maior capacidade de dados (por exemplo, `DatabarExpandedStacked`). |
| Tamanho do PNG é enorme | DPI padrão é 300. | Passe um argumento `resolution` menor para `save()` (por exemplo, `resolution=150`). |
| Leitor não consegue ler o código de barras | Contraste muito baixo para o dispositivo de leitura. | Garanta que o fundo seja branco e o primeiro plano preto; evite configurações de anti‑aliasing. |

Resolver esses problemas cedo economiza tempo ao integrar a criação de códigos de barras em fluxos de trabalho maiores.

## Próximos passos e tópicos relacionados

Agora que você pode **criar imagem de código de barras** programaticamente, você pode querer:

* **Incorporar o PNG em um relatório PDF** – veja nosso guia “Como adicionar imagens a PDF com Python”.
* **Gerar códigos de barras sob demanda em uma API Flask** – aprenda como retornar o PNG como resposta HTTP.
* **Processar em lote uma lista CSV de códigos de produto** – percorrer linhas e chamar o mesmo gerador para cada entrada.

Todas essas extensões usam o mesmo padrão central que você acabou de aprender: instanciar um gerador, configurá‑lo e salvar o resultado.

--- 

*Agora você sabe como **gerar imagens de código de barras** em Python usando um gerador de códigos de barras dedicado. Experimente diferentes configurações de linhas/colunas, teste outras simbologias e integre o código em suas próprias aplicações.*

## O que Você Deve Aprender a Seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como salvar PNG de um exemplo de gerador de código de barras em Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Gerar código de barras QR e salvar imagem com Python](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [Como gerar código de barras com Python, definir colunas e linhas](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)