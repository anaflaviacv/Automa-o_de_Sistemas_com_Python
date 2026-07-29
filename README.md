# Automação de Sistemas e Processos com Python 🚀

Este projeto consiste em um script de automação (RPA - Robotic Process Automation) desenvolvido em Python no formato de Jupyter Notebook (`.ipynb`). O objetivo é automatizar uma rotina diária de análise e envio de relatórios de vendas para a diretoria.

---

## 📋 Desafio & Cenário

Todos os dias, o sistema da empresa atualiza as vendas do dia anterior. A tarefa diária do analista consiste em:
1. Acessar uma pasta compartilhada no **Google Drive** onde a planilha de vendas é disponibilizada.
2. Baixar a planilha mais recente (`Vendas - Dez.xlsx`).
3. Calcular os seguintes indicadores:
   - **Faturamento total** (soma do valor final das vendas).
   - **Quantidade total** de produtos vendidos.
4. Enviar um e-mail formatado para a diretoria via **Gmail** com os dados consolidados.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

O projeto utiliza as seguintes tecnologias e pacotes Python:

- **[Python](https://www.python.org/)** (v3.13+): Linguagem de programação principal.
- **[Jupyter Notebook](https://jupyter.org/)**: Ambiente interativo para desenvolvimento e execução do código em blocos.
- **[PyAutoGUI](https://pyautogui.readthedocs.io/)**: Biblioteca para controle programático do mouse e do teclado, permitindo simular cliques, digitação e navegação no sistema operacional.
- **[Pandas](https://pandas.pydata.org/)**: Biblioteca para manipulação e análise de dados, utilizada para ler a planilha Excel e consolidar os cálculos.
- **[OpenPyXL](https://openpyxl.readthedocs.io/)**: Engine necessária para que o Pandas consiga abrir e interpretar arquivos do Excel (`.xlsx`).
- **[Pyperclip](https://github.com/asweigart/pyperclip)**: Biblioteca usada para copiar e colar textos no clipboard do sistema operacional. Ela resolve o problema do `pyautogui.write` que não lida bem com caracteres especiais e acentuação da língua portuguesa.
- **[Time](https://docs.python.org/3/library/time.html)**: Biblioteca nativa do Python para gerenciar pausas e tempos de espera necessários para o carregamento das páginas web.

---

## 🔄 Fluxo de Funcionamento do Código

O script executa o processo em três etapas principais:

### 1. Download do Relatório no Google Drive
- O script abre o menu Iniciar do Windows, digita "chrome" e abre o navegador.
- Insere o link da pasta do Google Drive onde o arquivo está hospedado.
- Aguarda o carregamento e executa cliques em coordenadas predefinidas (`x` e `y`) na tela para selecionar o arquivo e efetuar o download.

### 2. Leitura e Processamento dos Dados
- Carrega o arquivo baixado (`Vendas - Dez.xlsx`) usando o Pandas.
- Calcula a soma da coluna `Valor Final` para obter o **Faturamento**.
- Calcula a soma da coluna `Quantidade` para obter o total de **Produtos Vendidos**.

### 3. Redação e Envio do E-mail
- Abre uma nova janela do Chrome e acessa o Gmail.
- Clica no botão de criar novo e-mail ("Escrever").
- Preenche o destinatário (`anaflaviacovre+codigo@gmail.com`).
- Define o assunto do e-mail como `"Relatório de Vendas"`.
- Cola o corpo da mensagem formatado utilizando `pyperclip` e o atalho `Ctrl + V` para preservar formatação e acentos.
- Clica no botão de enviar.

---

## ⚠️ Detalhe Importante: Coordenadas da Tela

> [!WARNING]
> O PyAutoGUI baseia-se em posições de pixels na tela (coordenadas `x` e `y`). Como a resolução do monitor e a disposição das janelas variam de computador para computador, **as coordenadas fornecidas no código precisam ser calibradas** antes da execução em uma nova máquina.

### Como Calibrar as Coordenadas:
No final do notebook, há um bloco de código auxiliar feito especificamente para isso:
```python
import time
import pyautogui

time.sleep(5) # Dá 5 segundos para você posicionar o mouse sobre o botão desejado
print(pyautogui.position()) # Imprime as coordenadas x e y exatas
```
Basta rodar esse bloco, posicionar o mouse em cima do botão que você deseja que o script clique (como o botão de Download ou Escrever E-mail) e atualizar as coordenadas `x=` e `y=` nas funções `pyautogui.click()` correspondentes.

---

## 🚀 Como Executar o Projeto

1. Certifique-se de ter o Python instalado.
2. Ative o ambiente virtual contido na pasta `.venv` (ou crie um novo).
3. Instale as dependências executando no terminal:
   ```bash
   pip install pyautogui pandas openpyxl pyperclip ipython
   ```
4. Certifique-se de que o caminho da planilha baixada esteja correto na célula de leitura de dados:
   ```python
   caminho = r"C:\Users\User Fox\Downloads\Vendas - Dez.xlsx"
   ```
5. Calibre as posições dos cliques do mouse (`pyautogui.click(x=..., y=...)`) de acordo com a resolução da sua tela e a posição do seu navegador.
6. Execute as células do notebook ordenadamente.
