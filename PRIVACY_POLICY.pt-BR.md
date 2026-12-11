# Kaimori — Política de Privacidade

[English](./PRIVACY_POLICY.md) | [繁體中文](./PRIVACY_POLICY.zh-TW.md) | [日本語](./PRIVACY_POLICY.ja.md) | [한국어](./PRIVACY_POLICY.ko.md) | [Español](./PRIVACY_POLICY.es.md) | **Português (Brasil)** | [Deutsch](./PRIVACY_POLICY.de.md) | [Français](./PRIVACY_POLICY.fr.md)

**Última atualização:** 2026-12-08

---

## Seus dados pertencem somente a você

O **Kaimori** foi desenvolvido com uma arquitetura **Local-First** (prioridade local). Respeitamos a sua privacidade e projetamos o aplicativo com base na minimização de dados, ausência de rastreamento e ausência de anúncios.

### 1. Modo somente local (sem login)
- Caso você não faça login, todas as categorias, nomes de produtos, marcas, fotos, avaliações, anotações, históricos de preços e itens da lista de compras (incluindo observações de origem e links de referência) criados no Kaimori permanecem **exclusivamente no seu dispositivo** e nunca são transmitidos a servidores externos.

### 2. Login opcional e sincronização em nuvem (Kaimori Pro)
- **Informações da conta (minimização de dados):** Caso você opte por entrar com a Apple ou o Google, armazenamos apenas o seu identificador de usuário (User ID) e o seu endereço de e-mail opcional (compatível com o recurso "Ocultar Meu E-mail" da Apple) no Google Firebase. **Não** coletamos nem armazenamos o seu nome real em nosso banco de dados.
- **Sincronização em nuvem entre dispositivos:** Ao fazer login e assinar o **Kaimori Pro**, suas categorias, registros de produtos, histórico de preços, itens da lista de compras (incluindo observações de origem e URLs de referência) e miniaturas comprimidas são sincronizados por meio de conexões criptografadas para o seu espaço isolado no Google Firebase (Cloud Firestore e Cloud Storage), exclusivamente para o seu próprio acesso entre dispositivos e backup.
- **Verificação de assinatura:** Ao assinar ou restaurar uma assinatura, os comprovantes de transação da loja são verificados no servidor para confirmar o seu acesso ao Kaimori Pro e a sua cota mensal de créditos de IA.

### 3. Cadastro inteligente com IA e importação via compartilhamento opcionais (embalagens, recibos, links e capturas de tela)
- **Pré-verificação no dispositivo e extração de metadados:** Quando você aciona explicitamente uma leitura com IA ou uma importação via compartilhamento, as imagens passam primeiro por uma verificação offline no seu dispositivo quanto à nitidez e às características de recibo. Para links de produtos compartilhados, o título e a descrição públicos da página web são obtidos diretamente pelo seu dispositivo (sem raspagem de dados pelo servidor).
- **Reconhecimento em nuvem sem treinamento de modelos:** Somente após você acionar explicitamente o reconhecimento por IA e passar pela pré-verificação é que a imagem comprimida e/ou o texto compartilhado, o título/descrição da página e a URL de referência são transmitidos com segurança ao Google Cloud Vertex AI (Gemini) para extrair nome do produto, marca, categoria, preço, observação de origem ou itens do recibo. **Suas imagens e conteúdos compartilhados são utilizados exclusivamente para retornar os resultados do reconhecimento e nunca são utilizados para treinar modelos de IA.**
- **Extrato de créditos de IA e registros contra abuso:** Para manter saldos precisos de créditos de IA e prevenir abusos, o servidor mantém sob a sua conta um extrato de créditos somente leitura para o titular (excluído quando você exclui sua conta) e retém logs de sistema anonimizados (sem detalhes de produtos, fotos ou informações pessoais) por um período limitado (30 dias). Para evitar o uso repetido indevido do teste gratuito único, um hash criptográfico irreversível (sem dados pessoais recuperáveis) é registrado no momento em que o teste gratuito é resgatado.

### 4. Sem rastreamento, sem SDKs de anúncios e sem venda de dados
- O Kaimori **não rastreia** você em outros aplicativos ou sites (Tracking = No) e **não inclui** SDKs de publicidade de terceiros nem ferramentas de rastreamento comportamental.
- Nunca vendemos nem alugamos seus dados pessoais ou registros de compras a terceiros.

### 5. Permissões do dispositivo
- **Câmera e fototeca (opcional):** Utilizadas somente quando você fotografa ou seleciona miniaturas de produtos ou inicia o escaneamento com IA de embalagens ou recibos.
- **Notificações locais (opcional):** Utilizadas somente quando você ativa a opção "Lembrete de avaliação pendente em 3 dias", agendada localmente sem nenhum servidor externo de notificações push.
- **Exportação e importação de arquivos (opcional):** Ao exportar ou importar backups em JSON, os arquivos são tratados diretamente pela interface do sistema Arquivos sob o seu controle.

### 6. Exclusão de conta e dados
- Você pode excluir permanentemente a sua conta e todas as categorias, produtos, registros de preços, itens da lista de compras, registros de extrato de créditos e fotos armazenados na nuvem a qualquer momento dentro do aplicativo em **Menu e ajustes → Gerenciamento de conta → Excluir conta e dados na nuvem**, podendo escolher entre manter ou apagar os registros locais do seu dispositivo.

### 7. Fale conosco
Caso tenha qualquer dúvida sobre esta Política de Privacidade, entre em contato por meio do [Kaimori Support Issues](https://github.com/CypressKuo/kaimori-support/issues).
