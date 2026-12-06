# Ponderada: um Transformer para o abM

**Nome:** Gabriel Mutter

**Matrícula:** A2025.1A.0127

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

---

## O que fazer (apague esta seção na entrega, se quiser)

1. **Implemente os TODO**, sem mudar nada fora deles:
   - `modelo.py`: `codificacao_posicional`, `AtencaoMultiCabeca.forward` e `BlocoEncoder.forward`;
   - `analise.py`: `regra_da_maioria` e `teste_de_troca`.

   Não use `nn.MultiheadAttention`, `nn.TransformerEncoder` nem `F.scaled_dot_product_attention`.
   O `abm.py` vem pronto e não deve ser alterado.
2. **Rode os testes** até todos passarem: `python -m pytest testes -q`.
3. **Rode o notebook** `ponderada.ipynb` com a sua matrícula, do início ao fim (*Run All*), sem mudar os
   hiperparâmetros. Ele leva alguns minutos em CPU e grava `resultados.json`.
4. **Preencha o caderno** (`caderno.html`, no drive da turma). **Baixe o arquivo** e abra no navegador (Chrome,
   Edge ou Firefox): a pré-visualização do Drive mostra só o código. Use sempre o mesmo computador e o mesmo
   navegador, porque o que você escreve fica guardado nele. No fim, clique em *Baixar PDF* e salve como
   `caderno.pdf` na raiz do repositório.

## Entrega

O link deste repositório no GitHub, com:

- `modelo.py` e `analise.py` implementados;
- `ponderada.ipynb` executado, com as saídas;
- `resultados.json`;
- `caderno.pdf`;
- este README com nome, matrícula e o comando dos testes.

## pergunta

Um Transformer resolve o abM melhor que uma RNN? O que os seus próprios números sustentam, e o que não sustentam?
R: Em condições equivalentes (mesma representação com `nn.Embedding`, mesmo treino de 30 épocas e quantidade parecida de parâmetros — Transformer: 17.314, RNN simples: 12.770, LSTM: 15.938), meus números sustentam apenas que o Transformer (1,0) supera a RNN simples (0,747, acima dos 0,551 da regra da maioria) em sequências longas de 40 símbolos, onde a RNN simples fica entre 0,7327 e 0,763 em todas as faixas de distância. Por outro lado, os números não sustentam que o Transformer seja melhor que a RNN em sequências de 16 símbolos (os três atingem 1,0), não sustentam que o Transformer seja superior à LSTM (ambos obtêm 1,0 tanto em 16 quanto em 40 símbolos, e cada experimento foi rodado com apenas 1 semente), e não sustentam que o Transformer generalize a regra para posições inéditas (no treino sem M a partir da posição 11, ele acerta 1,0 nas posições vistas e cai para 0,504 nas não vistas).