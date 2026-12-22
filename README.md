# VetClinica

Aplicação web em OutSystems 11 Reactive para reunir as informações que a clínica mantinha em abas de uma planilha. A consulta liga o animal, o profissional, a evolução clínica e os resultados de exames.

## Escopo do MVP

Para o prazo proposto de 1,5 dia, o MVP prioriza o percurso da recepção ao atendimento. A gestão de leitos e a expansão física da clínica ficam fora desta primeira versão.

| Necessidade | Como avaliar |
| --- | --- |
| Pacientes e tutores | Cadastrar um responsável com contato e vincular um animal com raça e data de nascimento. Consultar o histórico do paciente. |
| Agendamento | Reservar consulta, exame ou procedimento. Tentar sobrepor horários do mesmo veterinário e verificar o bloqueio. |
| Prontuário eletrônico | Iniciar o atendimento, registrar a evolução e o tratamento, salvar e consultar a ficha pelo histórico. |
| Resultados e imagens | Solicitar um exame, registrar o resultado, anexar uma imagem de laudo e voltar à mesma ficha para conferir o vínculo. |
| Segurança e perfis | Comparar o acesso da recepção, do veterinário responsável e da administração, incluindo a leitura dos anexos. |

## Arquitetura

| Módulo | Responsabilidade |
| --- | --- |
| `VetClinica` | Telas Reactive, navegação, formulários, painel, agenda, cadastros e área clínica. |
| `VetClinica_BL` | Coordenação dos casos de uso, consultas, indicadores e verificações de acesso entre as telas e o Core Service. |
| `VetClinicas_CS` | Entidades, perfis, regras de gravação e validações compartilhadas pelos fluxos da clínica. |
| `VetClinica_CW` | Componentes reutilizáveis de cabeçalho, indicador, situação e lista vazia. |
| `VetClinica_IS` | Integração REST com o ViaCEP para consulta de endereço. |
| `VetClinica_Th` | Tema visual compartilhado e estilos da interface. |

Ao reagendar, a tela coleta o novo intervalo. A camada de negócio coordena o pedido e o Core Service concentra as verificações de gravação. Essa divisão permite reutilizar a mesma regra em diferentes telas. O tema define a aparência, enquanto os componentes encapsulam a estrutura dos elementos repetidos.

## Percurso dos dados

Um tutor pode ter vários pacientes. A agenda associa o paciente ao veterinário e ao intervalo de atendimento. O prontuário identifica a consulta de origem. Cada pedido de exame mantém o vínculo com a ficha, para que o resultado e o anexo possam ser consultados no histórico correto.

## Pastas e arquivos

- `src/` é a pasta destinada ao pacote de aplicação OutSystems em formato OAP. O arquivo reúne os módulos da solução.
- `read.md` descreve a solução e a organização do repositório. O `README.md` reproduz o mesmo conteúdo para leitura na página inicial do GitHub.

## Como avaliar a aplicação

1. Em um ambiente OutSystems 11 compatível, confira as dependências indicadas no Service Studio. A aplicação referencia Input Mask React, OutSystems Charts, OutSystems Maps e OutSystems UI.
2. Importe o pacote OAP no ambiente de avaliação. Confira as referências dos módulos e a conexão externa do ViaCEP antes de testar a consulta de endereço.
3. Configure contas de teste e os perfis adequados no ambiente de destino. Vincule um veterinário ativo à respectiva conta. Mantenha as credenciais fora do repositório.
4. Comece por espécie e raça, depois tutor, paciente e agendamento. A aplicação funciona com cadastros manuais e não depende de uma carga automática de dados.
5. Execute os cenários da tabela de escopo e confira o histórico após concluir o atendimento.

[Referência de arquitetura indicada no desafio](https://success.outsystems.com/documentation/best_practices/architecture/)

