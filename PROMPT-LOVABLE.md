# OpenSpec — SmartBank AI
## Objetivo
Criar um web app responsivo de banco digital com chat em português e tema azul escuro.
## Requisitos
- Etapa 1: dados fictícios locais, aviso permanente e nenhuma credencial.
- Conta corrente USD 2450, poupança USD 5800, dívida do cartão USD 420.
- Transações de novembro: mercado 120 e 110, restaurante 65, combustível 80, cinema 45, salário -3000. Positivo é saída.
- Responder saldo, extrato, dívida, gastos por categoria e três padrões de consumo com cálculos consistentes.
- Mostrar conversão demonstrativa USD 1 = BRL 5, sem afirmar cotação real.
- Identificar respostas locais; não simular conexão MCP ativa.
- Layout acessível, atalhos de perguntas, gráfico de gastos e mensagens em português.
## Aceitação
Saldo disponível 8250 USD; líquido 7830 USD; despesas 420 USD; alimentação 295 USD. Perguntas desconhecidas devem receber orientação sobre o escopo. Nenhum segredo no frontend. Preparar futura integração backend MCP sem implementá-la nesta etapa.
