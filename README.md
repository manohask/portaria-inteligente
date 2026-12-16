# Portaria Inteligente

Protótipo de automação industrial para controle de entrada de veículos, desenvolvido na **Atividade Extensionista II** do curso de Análise e Desenvolvimento de Sistemas.

**Autor:** Emanoel

## O que o sistema faz

1. O **sensor de presença** detecta o veículo na frente da cancela.
2. A **câmera** captura e lê a placa (leitura simulada, com percentual de confiança).
3. A **cancela** abre e o veículo entra.
4. O **telão** informa ao motorista em qual das **20 filas de espera numeradas** ele deve aguardar.
5. O veículo mais antigo é chamado automaticamente para uma das **2 docas de descarga** livres.
6. Ao finalizar a descarga, a doca é liberada e o próximo da fila é chamado.

Tratamento de situações especiais: leitura de placa inválida, placa já registrada e pátio lotado (as 20 filas ocupadas). Todos os eventos ficam no registro com data e horário.

## Como testar

- **Online:** acesse o link do GitHub Pages: `(https://manohask.github.io/portaria-inteligente/)`
- **Localmente:** baixe este repositório e abra o arquivo `index.html` no navegador. Não precisa instalar nada.

No painel, clique em **Simular chegada** (deixe a placa em branco para gerar uma aleatória ou digite uma no padrão `ABC1D23`). Use **Simular leitura com falha** para testar o erro de leitura e **Finalizar descarga** para liberar as docas.

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo.

## Limitações e próximos passos

A leitura de placa e os sensores são **simulados**. Como evolução, o projeto pode integrar câmera e sensor reais e um módulo de OCR para reconhecimento de placas.
