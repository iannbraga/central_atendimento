Perfeito. Essa será a estrutura oficial da documentação do **Central de Atendimentos — versão 1.2**.

Recebi também o arquivo HTML da aplicação. Vou utilizá-lo como referência principal para documentar o comportamento implementado, preservando os 11 capítulos que você definiu.

Há uma distinção que vamos manter ao longo do trabalho:

- **Comportamento implementado:** o que o código efetivamente executa.
- **Regra operacional:** como você utiliza o sistema no trabalho.
- **Limitação técnica:** o que a aplicação ainda não oferece.

Isso é especialmente importante para documentar transferência, lembretes, armazenamento local e identificação dos usuários.

## **Documentação funcional consolidada**

# **Central de Atendimentos**

Versão 1.2

Baseado no código-fonte enviado

### **1. Visão geral e fluxo do chamado**

A aplicação gerencia o ciclo de vida das solicitações, mantendo os dados originais e o histórico de movimentações.

**Fluxo principal**

1. **Pendente**

   Solicitação cadastrada, ainda não iniciada.
2. **Em andamento**

   Atendimento em execução.
3. **Aguardando**

   Pode assumir três situações: retorno, informações ou desenvolvimento.
4. **Aguardando validação**

   Solução aplicada, aguardando confirmação.
5. **Concluído**

   Atendimento finalizado.

**Desvios do fluxo**

Transferido

Encaminhado a outro setor.

Cancelado

Solicitação encerrada sem resolução.

O chamado também pode retornar a um status anterior quando o problema reaparecer.

### **2. Passo a passo do dia a dia**

1. Acessar a aplicação e selecionar **Quem é você?**.
2. Selecionar o próprio nome na equipe.
3. Registrar novas solicitações em **Novo chamado**.
4. Informar a demanda e preencher os demais dados disponíveis.
5. Acompanhar os chamados pelo painel e pelos filtros.
6. Abrir cada chamado para consultar os detalhes.
7. Registrar atualizações sempre que houver alguma novidade.
8. Atualizar o status conforme o andamento.
9. No encerramento do expediente, gerar o relatório WhatsApp.
10. Conferir a prévia, copiar ou enviar a mensagem.
11. Baixar o backup completo em JSON.

**Boa prática:** fazer o relatório e o backup diariamente, mesmo quando existirem chamados ainda pendentes.

### **3. Funcionalidades**

| Funcionalidade | Descrição                                                             |
| -------------- | --------------------------------------------------------------------- |
| Painel         | Exibe total, abertos, aguardando e concluídos.                        |
| Pesquisa       | Pesquisa por solicitante, empresa, demanda, descrição e responsáveis. |
| Período        | Filtra pela data de abertura.                                         |
| Responsável    | Filtra pelo responsável do atendimento ou resolução.                  |
| Prioridade     | Filtra por Baixa, Normal, Alta ou Urgente.                            |
| Só meus        | Exibe chamados associados ao usuário selecionado.                     |
| Status         | Checkboxes permitem selecionar vários status simultaneamente.         |
| Só em aberto   | Atalho para selecionar todos os status não encerrados.                |
| Ordenação      | Prioridade de status ou atualização mais recente.                     |
| Cards          | Apresentam resumo dos chamados e sua última movimentação.             |
| Detalhes       | Exibe informações completas e histórico.                              |
| Edição         | Altera os dados cadastrais e registra as alterações.                  |
| Atualização    | Registra uma movimentação e modifica o status.                        |
| Exclusão       | Remove definitivamente um chamado.                                    |

**Observação sobre os filtros:** a contagem exibida ao lado de cada status considera todos os chamados cadastrados, independentemente dos demais filtros selecionados.

### **4. Status, cores e ordem de prioridade**

A ordem padrão da lista representa a prioridade operacional definida para o suporte.

| Ordem | Status                 | Cor           | Descrição                                 |
| ----- | ---------------------- | ------------- | ----------------------------------------- |
| 1     | Pendente               | Âmbar         | Ainda não iniciado.                       |
| 2     | Em andamento           | Azul          | Alguém está trabalhando no chamado.       |
| 3     | Aguardando validação   | Verde-azulado | Solução aplicada, aguardando confirmação. |
| 4     | Aguardando informações | Amarelo       | Faltam informações do solicitante.        |
| 5     | Aguardando retorno     | Laranja       | Depende de resposta externa.              |
| 6     | Em desenvolvimento     | Azul-claro    | Encaminhado ao desenvolvimento.           |
| 7     | Transferido            | Roxo          | Encaminhado a outro setor.                |
| 8     | Concluído              | Verde         | Atendimento finalizado.                   |
| 9     | Cancelado              | Cinza         | Solicitação cancelada.                    |

central_atendimentos (1).html+1

**Particularidade do Aguardando retorno:** normalmente envolve uma espera de 15 a 120 minutos. O intervalo do lembrete deve ser ajustado conforme o tempo esperado de resposta.

**Critérios adicionais de ordenação:**

1. Primeiro, status.
2. Depois, prioridade: Urgente, Alta, Normal e Baixa.
3. Por último, chamado mais antigo primeiro.

### **5. Regras de negócio**

| Conceito                   | Regra                                                             |
| -------------------------- | ----------------------------------------------------------------- |
| Em aberto                  | Não está Transferido, Concluído ou Cancelado.                     |
| Atrasado                   | Está em aberto e possui prazo anterior à data atual.              |
| Aguardando                 | Soma Aguardando retorno e Aguardando informações no painel.       |
| Responsável                | Deve ser um integrante da equipe, conforme as opções disponíveis. |
| Responsável pela resolução | Pode ser um integrante ou um setor.                               |
| Histórico                  | Movimentações anteriores não são apagadas durante atualizações.   |
| Status                     | Alterado por meio de Registrar atualização.                       |
| Edição                     | Registra os campos modificados no histórico.                      |
| Cancelamento               | Preserva o chamado e seu histórico.                               |
| Exclusão                   | Remove definitivamente o chamado.                                 |

**Transferido:** deixa de ser considerado em aberto e não entra na contagem de atrasados. O sistema mantém seu registro e continua gerando lembretes até que seja concluído ou cancelado.

**Conversão de status antigos:**

- Pendente de verificação → Aguardando validação.
- Pendente de confirmação → Aguardando validação.

A conversão acontece automaticamente durante a migração dos dados e também na restauração de backups antigos.

central_atendimentos (1).html+1

### **6. Lembretes e notificações**

INTERVALO PADRÃO

# **10 minutos**

Configurado individualmente para cada chamado.

**Intervalos disponíveis**

Desligado

5 min

10 min

15 min

30 min

60 min

120 min

Funcionamento:

- O lembrete começa com a criação do chamado.
- O intervalo pode ser alterado no cadastro ou nos detalhes.
- Ao alterar o intervalo, a contagem é reiniciada.
- Concluído e Cancelado encerram os lembretes.
- Transferido continua gerando lembretes.
- Os avisos aparecem como cartões no canto da tela.
- Existe sinal sonoro e opção de notificação do navegador.
- É possível abrir o chamado diretamente pelo aviso ou dispensá-lo.

**Vários avisos simultâneos:** são exibidos até três chamados individualmente. Os demais são agrupados em um aviso resumido.

**Limitação:** os lembretes dependem da página aberta. Em segundo plano, o navegador pode atrasar a execução em aproximadamente um minuto. Ao reabrir a página, chamados cujo intervalo venceu podem gerar avisos.

central_atendimentos (1).html+1

### **7. Equipe e usuários**

A gestão de equipe permite:

- Adicionar integrantes.
- Remover integrantes.
- Criar setores.
- Associar membros a setores.
- Selecionar o usuário atual.
- Utilizar membros e setores nos campos de responsabilidade.

A lista de equipe é armazenada no navegador e incluída no backup JSON.

**Limitação importante:** selecionar um usuário não significa autenticar-se no sistema. Não existem login, senha ou controle de acesso. A identificação é apenas uma seleção de perfil salva localmente.

A remoção de um integrante não apaga suas movimentações anteriores.

### **8. Relatório WhatsApp**

O relatório é uma prestação de contas operacional.

Contém duas seções principais:

**Atendimentos movimentados no dia**

- Chamados que receberam movimentações na data escolhida.
- Empresa e solicitante.
- Demanda.
- Quem iniciou, continuou ou concluiu.
- Descrição das atividades.
- Status atual.

**Pendências anteriores ainda em aberto**

- Chamados de datas anteriores.
- Data e hora de abertura, quando disponíveis.
- Demanda e status.
- Prioridade.
- Prazo.
- Responsável.
- Última atualização.

Também apresenta um resumo quantitativo, incluindo movimentações, conclusões, pendências e atrasos.

Saídas disponíveis: abrir no WhatsApp, copiar o texto e baixar TXT.

**Importante:** o relatório não é um backup e não contém necessariamente todos os dados e históricos da aplicação.

### **9. Armazenamento, backup e restauração**

**Armazenamento**

Os registros ficam no LocalStorage do navegador.

Não existe sincronização automática entre computadores, navegadores ou perfis diferentes.

**Backup completo**

A opção Baixar backup completo exporta:

- Chamados.
- Histórico de movimentações.
- Dados da equipe e setores.
- Informações de versão e data da exportação.

**Padrão do nome do arquivo**

Exemplo de nomenclatura

&#x20;Copiar

`backup-atendimentos-AAAA-MM-DD-HH-MM.json`

Data e hora locais da exportação.

**Restauração**

A opção Restaurar backup importa um arquivo JSON anteriormente exportado.

- Valida a estrutura do arquivo.
- Solicita confirmação.
- Substitui os chamados atuais.
- Restaura também a equipe, quando presente no arquivo.
- Aplica a conversão dos status antigos.

Antes de restaurar, é necessário baixar um backup dos dados atuais.

### **10. Estrutura dos dados**

**Chamado**

| Campo           | Finalidade                         |
| --------------- | ---------------------------------- |
| id              | Identificador numérico.            |
| requester       | Solicitante.                       |
| company         | Empresa.                           |
| demand          | Resumo da demanda.                 |
| problem         | Descrição do problema.             |
| notes           | Observações.                       |
| extra           | Outras informações.                |
| status          | Situação atual.                    |
| assignee        | Responsável pelo atendimento.      |
| resolutionOwner | Responsável pela resolução.        |
| openedAt        | Data de abertura.                  |
| createdAt       | Data e hora técnica da criação.    |
| priority        | Prioridade.                        |
| dueAt           | Prazo.                             |
| notifyEvery     | Intervalo do lembrete.             |
| updatedAt       | Data e hora da última atualização. |
| updatedBy       | Autor da última atualização.       |
| history         | Histórico completo.                |

**Movimentação**

Cada entrada do histórico contém:

- `title`: título do evento.
- `description`: descrição da atividade.
- `by`: autor da movimentação.
- `at`: data e hora do registro.
- `status`: status registrado naquele momento.

**Como a hora de criação é registrada**

A data de abertura é preenchida separadamente e pode ser alterada na edição.

A hora técnica de criação é registrada automaticamente em `createdAt`, utilizando data e hora no padrão ISO.

Nos registros antigos que não possuem essa informação, a aplicação tenta recuperar a hora da primeira movimentação. Quando não existe horário disponível, não deve ser presumido um horário real.

### **11. Dicas e limitações**

| Situação             | Orientação                                                            |
| -------------------- | --------------------------------------------------------------------- |
| Trabalho em equipe   | Cada navegador possui sua própria base local.                         |
| Troca de computador  | Restaurar um backup no novo dispositivo.                              |
| Limpeza do navegador | Pode eliminar os registros locais.                                    |
| Relatório diário     | Não substitui o backup completo.                                      |
| Notificações         | Dependem da página aberta.                                            |
| Identificação        | Não existe autenticação por senha.                                    |
| Internet             | Necessária para carregar Vue e Tailwind pelas CDNs.                   |
| Histórico            | Registrar as novidades em vez de depender apenas da edição cadastral. |

## **6. Pontos de atenção para validar**

Antes de considerar esta documentação definitiva, existem três pontos que merecem confirmação:

**1. Comportamento de Transferido**

Validar

O código encerra a responsabilidade operacional do suporte, mas mantém os lembretes ativos. Precisamos definir se o suporte deve continuar acompanhando a execução pelo setor ou apenas manter o registro para consulta.

**2. Horário dos registros antigos**

Precisamos distinguir horários reais de horários recuperados tecnicamente, especialmente nos dados importados.

**3. Compartilhamento dos dados**

A aplicação atual não possui banco central. O compartilhamento depende de exportação e importação de backups.

## **7. Controle de evolução da documentação**

Minha proposta é mantermos este documento como referência funcional da versão 1.2 e registrar cada alteração futura com:

- Número da versão.
- Data da alteração.
- Funcionalidade modificada.
- Regra de negócio afetada.
- Impacto nos dados existentes.
- Necessidade de migração ou atualização de backup.

**Próximo passo:** podemos transformar esta documentação em um arquivo `README.md` no próprio GitHub, deixando o repositório com uma documentação oficial, versionada e atualizada junto com a aplicação.
