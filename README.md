# 🔗 Padrões de Integração em Python

> Sete padrões para integrar uma plataforma de e-commerce a um ERP sem perder pedidos, sem duplicar registros e sem depender de intervenção manual fora do horário comercial. Cada módulo nasceu de um problema real enfrentado numa integração em produção (cerca de 1.600 pedidos por mês) e foi reescrito aqui de forma genérica, com dados fictícios e testes automatizados.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![pytest](https://img.shields.io/badge/pytest-27_testes-0A9EDC?style=flat&logo=pytest&logoColor=white)](https://docs.pytest.org)

> ⚖️ **Uso do código.** Exemplos didáticos escritos pelo autor a partir da sua experiência profissional, sem a lógica de negócio, os dados ou o código de qualquer empresa. Todos os direitos reservados. Não é permitido o uso comercial sem autorização.

---

## 🎯 Por que este repositório

A maior parte do trabalho em uma integração está nas exceções: o ERP desligado à noite, dois avisos do mesmo pedido chegando juntos, a plataforma mudando um status por conta própria, a promoção que precisa entrar às 8h e sair às 18h, o pedido que mistura produto e curso. Cada módulo aqui resolve um desses problemas de forma isolada e testável.

A arquitetura completa em que esses padrões foram aplicados está descrita no [estudo de caso da integração e-commerce x ERP](https://github.com/heberthaugusto/integracao-ecommerce-erp-estudo-de-caso).

## 📦 Os padrões

Cada linha traz o problema e a solução em uma frase. O número ao lado da solução leva a uma nota, no fim da página, com o detalhe técnico.

| Módulo | Problema | Solução em uma frase |
|---|---|---|
| [`webhook_app.py`](padroes/webhook_app.py) | Quem descobre o endereço do receptor consegue disparar ações no ERP. E, se a resposta demora, a plataforma reenvia o aviso e o pedido chega duas vezes | Só aceita aviso com assinatura válida, responde na hora e processa em segundo plano[^webhook] |
| [`estado_json.py`](padroes/estado_json.py) | Dois avisos do mesmo pedido chegam ao mesmo tempo e ambos iniciam a importação | Anota o que já foi feito com cada pedido e atende um aviso por vez, então o pedido só é importado uma vez[^estado] |
| [`fila_retentativas.py`](padroes/fila_retentativas.py) | O ERP fica desligado fora do horário comercial, e o pedido feito à noite não tem para onde ir | Guarda a ação em uma fila e repete quando o ERP volta, sem desistir e sem duplicar[^fila] |
| [`sincronizacao_com_espera.py`](padroes/sincronizacao_com_espera.py) | O estoque sobe antes de o lote novo ser precificado, e o site vende com o preço desatualizado | Aumento de estoque espera um prazo antes de ir para o site. Redução vai na hora[^espera] |
| [`agenda_promocoes.py`](padroes/agenda_promocoes.py) | A plataforma não agenda preço promocional | Confere a cada minuto se alguma promoção deve entrar ou sair, e continua funcionando se o banco do ERP cair[^agenda] |
| [`dividir_pedido_misto.py`](padroes/dividir_pedido_misto.py) | Produto físico e serviço no mesmo pedido precisam de notas fiscais diferentes | Divide o pedido em dois, com os valores fechando ao centavo. Se algo não bate, não divide[^misto] |
| [`status_idempotente.py`](padroes/status_idempotente.py) | A resposta "já está nesse status", tratada como erro, gerou cerca de 3.000 retentativas em um único pedido | Se o pedido já está no status desejado, considera resolvido e para de tentar[^status] |

## ✨ Lições que o código carrega

- **Tudo precisa poder ser repetido sem estrago (idempotência).** Webhooks são reenviados, reconciliações reprocessam e usuários repetem a mesma ação. Executar de novo não pode duplicar nem alterar o resultado.
- **Fila sem prazo de desistência, mas com contador.** O sistema externo pode ficar horas indisponível. O que indica um item preso é o número de tentativas, não um tempo limite.
- **Decisão separada da execução (funções puras).** `decidir`, `dividir_pedido`, `classificar_resposta` e `decidir_envio_estoque` só recebem dados e devolvem a resposta, sem tocar em rede nem em disco. Por isso todos os cenários têm teste.
- **Em caso de divergência, não executar.** Quando duas fontes discordam ou os valores não fecham, o pedido vai para o tratamento manual com o motivo registrado, sem gravar um dado incorreto.
- **Dinheiro em `Decimal`.** Com arredondamento explícito e destino definido para a diferença de centavos.
- **Cache como resiliência.** A última leitura válida da fonte é usada até que ela volte a responder. Uma promoção não deixa de entrar porque o banco ficou indisponível minutos antes do horário.

## 🚀 Como rodar

```bash
pip install -r requirements.txt
pytest                       # 27 testes, menos de 1 segundo
```

Servidor de exemplo com fila e lock funcionando de ponta a ponta:

```bash
python exemplos/servidor_exemplo.py                   # terminal 1
python exemplos/enviar_webhook_assinado.py criado 42  # terminal 2
python exemplos/enviar_webhook_assinado.py pago 42
```

O "ERP" simulado fica fora do ar em minutos ímpares. Envie um evento nesse momento e a ação é gravada em `exemplos/dados/fila.json`; no minuto seguinte a fila reprocessa e o pedido aparece em `exemplos/dados/estado.json`. Envie o mesmo evento duas vezes e observe que nenhum registro é duplicado.

## 📁 Estrutura

```
├── padroes/                 Um módulo por padrão, com docstring explicando o problema e a solução
├── tests/                   Um arquivo de testes por módulo (pytest)
├── exemplos/
│   ├── servidor_exemplo.py          Receptor completo: webhook + lock + estado + fila
│   └── enviar_webhook_assinado.py   Cliente que assina e envia um evento
├── requirements.txt
└── pytest.ini
```

## 🧰 Stack

Python 3.10+, Flask, `threading`, `hmac`, `decimal`, `dataclasses`, pytest. Sem banco de dados e sem dependência de nenhuma plataforma: tudo que é externo entra por injeção de dependência (funções e clientes passados por parâmetro), o que também torna o código testável.

---

## 👤 Autor

**Heberth Augusto**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat)](https://www.linkedin.com/in/heberth-augusto-ti/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/heberthaugusto)

*Desenvolvido com IA generativa (Claude) como ferramenta de trabalho, a partir de padrões projetados, validados e mantidos pelo autor em produção.*

---

## 📝 Notas

[^webhook]: **Receptor de webhooks.** Aplicação Flask. A assinatura é um HMAC-SHA256 do corpo da requisição, calculado com o segredo do aplicativo e conferido com `hmac.compare_digest`. O endpoint só valida, registra e devolve 200. A comunicação com o ERP roda em uma thread e, se falhar, o evento vai para a fila de retentativas.

[^estado]: **Estado e trava por pedido.** `EstadoJson` é um mapa (pedido → dados) salvo em arquivo JSON com gravação atômica: escreve em um arquivo temporário e renomeia, então uma queda no meio da escrita não corrompe o arquivo. `LocksPorChave` cria uma trava por pedido, e pedidos diferentes não esperam uns pelos outros. `processar_uma_vez` junta os dois: trava, relê o estado, decide e grava.

[^fila]: **Fila de retentativas.** A fila é um arquivo JSON e não aceita a mesma ação duas vezes para o mesmo pedido. `JanelaFuncionamento` informa os horários em que o ERP está ligado. Fora deles a fila nem tenta, o que evita encher o log de erros de conexão. Não há prazo de desistência: o contador de tentativas é que mostra um item preso, que precisa de intervenção humana.

[^espera]: **Sincronização com espera.** `decidir_envio_estoque` devolve "aguardar" quando o estoque aumentou (possível recebimento de mercadoria) e "enviar" nos demais casos. As chaves em espera ficam em JSON, para a espera sobreviver a uma reinicialização do serviço. Ao fim do prazo, preço e estoque são enviados juntos.

[^agenda]: **Agenda de promoções.** São duas frequências separadas. A agenda é relida do banco do ERP no máximo a cada 5 minutos e salva em arquivo (cache). O relógio roda a cada minuto e trabalha só sobre esse arquivo. Se o banco cair, vale a última agenda salva, e a promoção ainda entra e sai no horário. A regra fica em `decidir`, uma função pura: recebe a agenda, as promoções já aplicadas e o horário, e devolve a lista de ações. Por isso é testada sem banco e sem API.

[^misto]: **Divisão de pedido misto.** Plataforma e ERP precisam concordar sobre o que é serviço. O desconto é rateado na proporção dos itens de cada lado, o frete fica no pedido de produtos e a soma dos dois pedidos é conferida contra o total pago. Tudo em `Decimal`. Qualquer divergência devolve `NaoDividir` com o motivo, e o pedido segue para o tratamento manual.

[^status]: **Status idempotente.** `classificar_resposta` lê a resposta da API e devolve OK, JA_ESTAVA ou ERRO. JA_ESTAVA conta como sucesso, porque o objetivo ("o pedido estar no status X") foi alcançado por outro caminho, como quando a transportadora marca a entrega antes da integração.
