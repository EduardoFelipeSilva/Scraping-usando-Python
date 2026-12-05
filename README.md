# Web Scraping com Python

Script que acessa o site **CoinMarketCap** e lista o **nome e o preço das 10 principais criptomoedas**, usando **Requests** e **BeautifulSoup**. O código é comentado passo a passo, do pedido HTTP à extração dos elementos da página.

## ▶️ Como executar

```bash
pip install requests beautifulsoup4
python Scraping.py
```

Saída esperada:

```
1. Nome: BTC | Preço: $...
2. Nome: ETH | Preço: $...
```

> As classes CSS do site mudam com o tempo. Se a lista vier vazia, atualize os seletores em `Scraping.py`.

## 👤 Autor

**Eduardo Felipe da Silva** – estudante de Análise e Desenvolvimento de Sistemas na Fatec Ferraz de Vasconcelos.
[LinkedIn](https://www.linkedin.com/in/eduardo-felipe-da-silva-471172286) · [GitHub](https://github.com/EduardoFelipeSilva)
