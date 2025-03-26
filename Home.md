# Tutorial: Black - Linter para Python

## 1. Introdução
Black é um formatador de código para Python que aplica regras de estilo automaticamente, garantindo um código mais legível e padronizado.

## 2. Instalação do Black
Para instalar o Black, utilize o seguinte comando:

```bash
pip install black
```

Se desejar instalá-lo globalmente, utilize:

```bash
pip install --user black
```

## 3. Integração com o Ambiente de Desenvolvimento

### VS Code
1. Instale a extensão Python.
2. No arquivo `settings.json`, adicione:

```json
{
    "python.formatting.provider": "black",
    "editor.formatOnSave": true
}
```

### PyCharm
1. Acesse **File > Settings > Tools > Black**.
2. Ative a opção **Use Black**.

### Terminal/CLI
Para formatar arquivos manualmente, use:

```bash
black nome_do_arquivo.py
```

Para formatar um diretório inteiro:

```bash
black .
```

## 4. Estilização Automática
Black formata o código automaticamente, ajustando espaçamentos, indentando corretamente e quebrando linhas longas.

### Exemplo:

**Antes:**

```python
def soma(a,b): return a+b
```

**Depois de rodar o Black:**

```python
def soma(a, b):
    return a + b
```

## 5. Guias de Estilo Utilizados pelo Black
Black segue principalmente as diretrizes da PEP 8, mas também implementa algumas regras próprias para manter a consistência do código.

## 6. Regras de Estilo Configuráveis
Black tem poucas opções configuráveis, mas algumas podem ser ajustadas via linha de comando ou arquivo de configuração (`pyproject.toml`). Três exemplos são:

### Comprimento máximo da linha (`--line-length`)

```bash
black --line-length 88 script.py
```

Padrão: 88 caracteres por linha.

### Formato de aspas (`--skip-string-normalization`)

```bash
black --skip-string-normalization script.py
```

Mantém aspas simples e duplas como estão no código original.

### Exclusão de arquivos (`--exclude`)

```bash
black --exclude "test_.*\.py" .
```

Exclui arquivos que começam com `test_` do processo de formatação.

## 7. Exemplo de Código Antes e Depois do Black

**Código original:**

```python
class Exemplo: def __init__(self,valor): self.valor=valor def mostrar(self):print(self.valor)
```

**Após rodar o Black:**

```python
class Exemplo:
    def __init__(self, valor):
        self.valor = valor

    def mostrar(self):
        print(self.valor)
```

## 8. Conclusão
Black é uma ferramenta poderosa para manter a uniformidade do código Python. Sua integração simples e automação ajudam no desenvolvimento de códigos mais limpos e organizados.

