# UBS Gestão — Protótipo navegável

Protótipo acadêmico de um sistema integrado de gestão de atendimentos para Unidade Básica de Saúde.

## Abrir localmente
Extraia o ZIP e abra `index.html` em um navegador atualizado. Não requer instalação, dependências ou banco de dados.

## Funcionalidades
- Dashboard com indicadores demonstrativos.
- Cadastro e busca de pacientes fictícios.
- Registro de chegada e fila de atendimento.
- Alteração de status: aguardando, em atendimento e concluído.
- Controle demonstrativo de estoque e registro de dispensação.
- Relatórios administrativos ilustrativos.
- Monitoramento opcional de acessos com Google Analytics 4, mediante consentimento do visitante.

## Monitoramento de acessos — Google Analytics 4
O protótipo já está configurado com o ID de medição `G-K94Y8GXX9N`. Não é necessário inserir outro identificador.

O carregamento do Google Analytics depende do aceite do visitante no aviso de privacidade. Se o visitante recusar, o script de análise não é iniciado. A escolha fica salva no navegador. Para testar novamente o aviso, limpe os dados do site no navegador ou remova a chave `ubs-analytics-consent` do armazenamento local.

Eventos enviados ao GA4:
- `prototype_visit`: visita inicial ao protótipo.
- `module_view`: abertura de um módulo, com o identificador do módulo.

Não são enviados os valores digitados nos formulários. Não utilize nomes, CPF, informações de saúde ou outros dados pessoais reais no protótipo.

Para ativar a coleta, publique esta versão no GitHub Pages e abra o site publicado. Aceite a análise no aviso de privacidade e confira o relatório **Tempo real** no Google Analytics. Os dados podem levar algum tempo para aparecer.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub, por exemplo `ubs-gestao-prototipo`.
2. Envie `index.html` e `README.md` para a raiz do repositório.
3. Abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação. O GitHub mostrará o endereço público na página Pages.

## Limitações e cuidados
Este é um protótipo front-end estático. Não possui backend, banco de dados centralizado, autenticação real, integração com sistemas oficiais de saúde ou controles de segurança para operação clínica.

Os dados criados são armazenados apenas no navegador e dispositivo de cada visitante (`localStorage`); não são compartilhados entre pessoas. Podem ser removidos ao limpar os dados do navegador.

**Não utilize dados reais de pacientes.** Este protótipo não deve ser usado em atendimento real, prontuário, prescrição ou dispensação clínica. O aviso de consentimento é uma implementação demonstrativa e deve ser revisado para atender às exigências aplicáveis de privacidade e LGPD antes de qualquer uso público ou institucional.

Projeto extensionista: análise do uso e da eficiência da tecnologia aplicada à gestão de atendimentos e serviços nas Unidades Básicas de Saúde.
