# Web Scraping de Preços - E-commerce

Aplicação Python para extração de dados de preços de produtos de e-commerce, desenvolvida como atividade acadêmica.

## Site Alvo

**https://books.toscrape.com** — site sandbox criado especificamente para prática de web scraping, de uso livre e legal.

## Funcionalidades

- Varredura automática de múltiplas páginas do catálogo
- Extração de título, preço (£), disponibilidade e avaliação de cada produto
- Armazenamento dos dados em arquivo CSV
- Exibição de resumo estatístico (preço mínimo, máximo, médio, distribuição por avaliação)

## Tecnologias

- **Python 3.x**
- **requests** — requisições HTTP
- **BeautifulSoup4** — análise e parsing do HTML

## Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/webscraping-ecommerce.git
cd webscraping-ecommerce

# Instale as dependências
pip install requests beautifulsoup4
```

## Uso

```bash
python scraper.py
```

Os dados serão salvos automaticamente em `produtos.csv`.

Para ajustar o número de páginas coletadas, edite o parâmetro `max_pages` na chamada `scrape_all()`:

```python
# Coletar até 10 páginas (~200 produtos)
products = scrape_all(max_pages=10)
```

## Estrutura do CSV gerado

| Campo               | Descrição                          |
|---------------------|------------------------------------|
| `titulo`            | Nome do produto                    |
| `preco_gbp`         | Preço em libras esterlinas (£)     |
| `disponibilidade`   | "In stock" ou "Out of stock"       |
| `avaliacao_estrelas`| Avaliação de 1 a 5 estrelas        |
| `url`               | Link direto para o produto         |

## Estrutura do Projeto

```
webscraping-ecommerce/
├── scraper.py      # Script principal de web scraping
├── produtos.csv    # Dados extraídos (gerado após execução)
└── README.md       # Documentação
```

## Ética e Conformidade

- O site `books.toscrape.com` é destinado exclusivamente à prática de web scraping
- O script implementa delay entre requisições (`time.sleep`) para não sobrecarregar o servidor
- Nenhum dado pessoal é coletado
- O `robots.txt` do site permite scraping

## Exemplo de Saída

```
Iniciando scraping em: https://books.toscrape.com/catalogue/page-1.html
Coletando até 5 páginas...

  Processando página 1 ...  -> 20 produtos coletados (total: 20)
  Processando página 2 ...  -> 20 produtos coletados (total: 40)
  ...

==================================================
RESUMO DA EXTRAÇÃO
==================================================
Total de produtos coletados :  100
Preço mínimo                : £10.99
Preço máximo                : £59.99
Preço médio                 : £35.24
```
