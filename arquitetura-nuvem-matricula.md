**Arquitetura de Nuvem: Sistema de Matrícula Online PUCPR**

Aluna: Alice Fernanda Soldi Nardelli

Atividade Somativa 2 da disciplina de Cloud Computing

Este documento apresenta a arquitetura proposta para o sistema de matrícula online, as justificativas de cada decisão e o link do vídeo.

**Contexto e premissas**

O sistema de matrícula online da PUCPR precisa continuar disponível nas duas aberturas anuais de inscrição, quando a carga sobe de 10.000 para 20.000 inscrições, e passou a ter um público 10 vezes maior desde a semana 7. A arquitetura abaixo parte dessas premissas:

- **Carga original:** 10.000 inscrições em média e 20.000 no pico (enunciado).

- **Escopo ampliado:** público 10 vezes maior. Este documento assume 100.000 inscrições em média e 200.000 no pico, uma leitura direta do enunciado.

- **Sazonalidade:** o pico ocorre apenas duas vezes ao ano. Fora dele a carga é baixa, então o custo ocioso deve ser mínimo e a escala deve ser elástica.

- **Dois fluxos:** (1) o estudante informa dados, paga e envia documentos; (2) o sistema valida pagamento e documentos, gera o contrato, libera a consulta para outros sistemas e avisa o estudante.

- **Restrição de custo:** só entram na demonstração recursos cobertos pela licença de estudante, sem custo adicional.

- **Dados pessoais:** nomes, documentos e contratos de estudantes estão sujeitos à LGPD, o que pesa nas decisões de segurança.

**Arquitetura proposta**

A proposta é uma arquitetura em camadas, com a aplicação em PaaS e o processamento do contrato desacoplado por uma fila, de modo que um pico de inscrições não derrube o sistema: o estudante recebe a confirmação de que os dados estão sendo processados e a validação acontece no ritmo que a capacidade permitir.

<img src="imagens/media/image1.png" style="width:6in;height:3.8125in" alt="arquitetura proposta · 2 fluxos, 4 camadas" />

O estudante entra pelo App Service, a matrícula espera na fila e a Function a processa, gravando documentos e contratos na camada de dados. Rede, segredos, monitoramento e custo cobrem todos os recursos. O App Service recebe os dados e o curso escolhido, guarda os documentos no Blob, registra o pagamento no SQL e publica uma mensagem na fila, respondendo ao estudante que os dados estão em processamento. No fluxo 2, uma Function disparada pela fila confere pagamento e documentos, gera o contrato, grava o resultado no SQL, libera a consulta do contrato para outros sistemas por uma API de leitura e envia a mensagem de boas-vindas.

Itens como WAF, cache e segunda região fazem sentido para o escopo de 10 vezes, mas podem ter custo fora da licença de estudante. Por isso são descritos nas seções 5 e 6 como evolução, e não entram na demonstração.

**Provisionamento dos recursos**

O provisionamento segue o princípio de criar o menor tamanho que demonstre cada capacidade e deixar a escala para as regras, já que a carga é sazonal. Os recursos do projeto ficam em um único grupo de recursos (rg-matricula-pucpr), na mesma região, para simplificar o gerenciamento, a cobrança por projeto e a exclusão ao final.

1.  **Grupo de recursos e região.** O grupo rg-matricula-pucpr reúne os recursos do projeto, na região permitida pela assinatura de estudante, o que simplifica a cobrança por projeto e a exclusão ao final.

2.  **Rede virtual** vnet-matricula, base para separar aplicação e dados e para aplicar regras de NSG com o mínimo de portas abertas.

3.  **Storage Account** adspucpr2026ali com replicação local (LRS), a opção mais barata, com o contêiner privado documentos, a fila matriculas-pendentes e exclusão reversível e controle de versão ativados no Blob.

4.  **Azure SQL Database.** Servidor ads-matricula e banco sqldb-matricula, usando a oferta gratuita do Azure SQL no modelo serverless, pois a carga ociosa é pequena fora das aberturas de inscrição. A autenticação é somente pelo Microsoft Entra ID, sem login e senha de banco.

5.  **App Service Plan e Web App.** Web App ads-alice (Linux) no plano plan-matricula. O plano foi criado em Basic (B1) e elevado para Standard (S1), nível mínimo que oferece escala automática e slots de implantação.

6.  **Function App** ads-puc no plano Flex Consumption (.NET, modelo isolado), que escala com o gatilho de fila e cobra pelo uso.

7.  **Key Vault** ads-pucpr (Standard), com controle de acesso por RBAC e exclusão reversível, para guardar as strings de conexão.

8.  **Monitoramento e custo.** O Application Insights ads-puc usa um workspace do Log Analytics. A regra de alerta aviso e o grupo de ação matricula-puc cuidam dos avisos, e o orçamento orcamento (US\$ 30 por mês) protege o crédito no Cost Management.

O plano plan-matricula em S1 custa cerca de US\$ 0,116 por hora por instância. Com o mínimo de 2 instâncias, isso dá perto de US\$ 5,60 por dia, então o S1 fica ligado apenas durante o teste e a gravação do vídeo. Depois, a escala automática é desligada e o plano volta para B1, e o grupo de recursos é excluído após a avaliação, para preservar o crédito de US\$ 100 da assinatura de estudante.

**Gerenciamento e monitoramento**

O monitoramento foi pensado para responder a três perguntas durante a abertura de inscrições: o sistema está no ar, está lento e está acumulando matrículas sem processar. Cada alerta aponta para uma ação definida. Os alertas usam o grupo de ação matricula-puc, que envia e-mail ao responsável. Já existem a regra de alerta aviso (CPU do plano acima de 70%, severidade 2) e o orçamento orcamento, de US\$ 30 por mês, com avisos em 50%, 80% e 100%. Os logs de todos os recursos vão para um único Log Analytics workspace, o que permite consultar a jornada de uma matrícula, do portal ao contrato, em um só lugar. Um painel (dashboard) do Azure pode reunir disponibilidade, CPU, fila e custo para acompanhamento nos dias de pico. O Azure Advisor complementa com recomendações de custo, segurança e confiabilidade. A escolha por serviços nativos do Azure evita instalar e manter uma ferramenta de monitoramento à parte, e o orçamento com alertas protege o crédito da assinatura de estudante.

**Segurança**

O sistema guarda dados pessoais e documentos de estudantes e processa pagamentos, então a segurança segue o princípio de menor privilégio e de nenhuma senha em código. As medidas abaixo cabem na licença de estudante.

- **Rede:** NSG por sub-rede liberando apenas as portas necessárias, e regras de firewall no Azure SQL e no Storage para aceitar somente a aplicação. Isso reduz a superfície de ataque.

- **Identidade e acesso:** o Azure SQL aceita somente autenticação do Microsoft Entra ID, sem login e senha de banco, e o Key Vault usa controle de acesso por função (RBAC) com permissões mínimas por pessoa e conta de serviço, e autenticação multifator para quem administra a assinatura.

- **Segredos:** Key Vault (ads-pucpr) com RBAC e exclusão reversível guarda as strings de conexão, de modo que o código não carrega senha. O próximo passo é dar ao App Service e à Function uma identidade gerenciada para ler o cofre, o que não é mostrado na demonstração.

- **Dados em trânsito e em repouso:** HTTPS obrigatório com TLS atual no portal e criptografia em repouso, que o Azure já aplica por padrão ao Storage e ao SQL.

- **Documentos dos estudantes:** contêiner privado, sem acesso anônimo, com acesso temporário por assinatura de acesso compartilhado (SAS) apenas quando necessário. Atende ao cuidado exigido pela LGPD.

- **Postura e conformidade:** Microsoft Defender for Cloud no nível gratuito e recomendações do Azure Advisor para apontar configurações fracas.

**Evolução para o escopo de 10 vezes (fora da demonstração):** um Application Gateway com WAF ou o Azure Front Door com WAF na frente do portal, para filtrar ataques comuns da web e tráfego malicioso durante as aberturas de inscrição, quando o sistema fica mais exposto. Esses serviços costumam ter custo por hora e podem não caber no crédito de estudante, por isso ficam como recomendação justificada, e não como recurso provisionado.

A proteção contra-ataques de negação de serviço em nível básico já é incluída na plataforma Azure.

**Redundância, escalabilidade, resiliência, backup e restore**

O requisito mais crítico é não ficar indisponível nas aberturas de inscrição. Por isso a escalabilidade e o desacoplamento pela fila vêm primeiro, e a redundância e o backup protegem contra falhas e perda de dados.

**Escalabilidade.** O plano plan-matricula (Standard S1) tem escala automática configurada: acrescenta 1 instância quando a CPU média passa de 70% por 10 minutos e remove 1 quando fica abaixo de 30%, com mínimo de 2 instâncias para não depender de uma só e máximo de 5 para controlar custo. A Function em Flex Consumption escala com o tamanho da fila, e o Azure SQL pode subir de nível de serviço antes da abertura de inscrições. Como o pico é previsível (duas vezes ao ano), vale também um agendamento de escala que aumenta a capacidade antes da data de abertura. Para o público 10 vezes maior, eleva-se o máximo de instâncias e o nível do banco, e a fila garante que um excesso momentâneo de inscrições espere em vez de falhar.

**Redundância e alta disponibilidade.** Duas ou mais instâncias da aplicação evitam ponto único de falha, e o Storage usa replicação local (LRS), com três cópias dentro da região. A redundância de zona da Function ficou desabilitada por custo. Para o escopo ampliado, a recomendação é usar zonas de disponibilidade nos serviços que suportam e, no limite, uma segunda região com failover, o que costuma exigir níveis pagos e por isso fica documentado, não provisionado.

**Resiliência.** A fila mantém as mensagens se a Function falhar e permite nova tentativa automática, com uma fila de mensagens com falha para os casos que não processam, de modo que nenhuma matrícula se perde. Implantações por slot permitem trocar de versão e voltar atrás rapidamente se algo der errado em pleno período de inscrição.

**Backup e restore.** O Azure SQL faz backups **automáticos** e permite restaurar o banco para um ponto no tempo, o que cobre exclusão ou corrupção de dados de matrícula. Nos documentos, a conta adspucpr2026ali já tem exclusão reversível (soft delete) e controle de versão ativados no Blob. O restore deve ser testado antes de cada abertura de inscrições, porque um backup não testado não garante recuperação, e o vídeo mostra a tela de restauração. Se a arquitetura incluir máquinas virtuais, é adicionado um cofre dos Serviços de Recuperação com política de backup diário e retenção definida.

**Vídeo de overview:** <https://youtu.be/wC0GOXLgc5s>

**Observações:** Declaro que utilizei ferramenta de inteligência artificial generativa (Claude, Anthropic) como apoio à estruturação do texto e correção gramatical, bem como, eventuais duvidas. Confirmo que revisei integralmente o conteúdo produzido com apoio da ferramenta e assumo total responsabilidade por ele, incluindo a exatidão das informações e das referências apresentadas.
