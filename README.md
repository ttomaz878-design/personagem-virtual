PERSONAGEM VIRTUAL PARA IPHONE

O QUE É
Aplicativo web (PWA) em português, feito para Safari/iPhone. O código roda no navegador; as respostas são geradas online pela API escolhida. O histórico de conversa e a chave ficam no armazenamento local do navegador.

IMPORTANTE SOBRE API
A assinatura do ChatGPT não inclui uso da API. Você precisa criar uma chave e habilitar faturamento/créditos no provedor. OpenAI: https://platform.openai.com/api-keys
Modelo padrão: gpt-4o-mini
Alternativa: OpenRouter (https://openrouter.ai/keys), selecionar OpenRouter nas configurações e usar um identificador de modelo suportado, por exemplo openai/gpt-4o-mini.

COMO USAR NO IPHONE
1. Hospede os arquivos desta pasta em um site estático com HTTPS (por exemplo, Cloudflare Pages ou GitHub Pages). O Safari exige HTTPS para instalar como PWA.
2. Abra o endereço publicado no Safari.
3. Toque em Compartilhar > Adicionar à Tela de Início.
4. Abra o ícone criado.
5. Toque na engrenagem, escolha o provedor, cole sua chave de API e salve.
6. Importe o arquivo Falas_da_outra_pessoa.txt ou o ZIP que contém o TXT exportado do WhatsApp. O processamento é feito no navegador; o arquivo inteiro não é enviado. Somente até 12 exemplos curtos selecionados e as mensagens recentes da conversa são enviados ao provedor junto com a solicitação.

PRIVACIDADE E LIMITAÇÕES
- A chave é salva no localStorage do navegador. Não é um cofre seguro: qualquer pessoa com acesso ao aparelho/perfil do navegador pode potencialmente encontrá-la. Para maior segurança, não compartilhe o aparelho e remova a chave quando terminar.
- As mensagens que você envia e as respostas geradas são transmitidas ao provedor de IA escolhido para gerar a resposta. Consulte a política de retenção/privacidade desse provedor.
- O arquivo de referência é analisado localmente. Não envie o histórico completo automaticamente.
- A personagem é uma simulação inspirada no estilo textual fornecido, não a pessoa real.
- A versão atual usa um contexto de conversa recente e exemplos de estilo; não implementa memória semântica de longo prazo ou fine-tuning.
- A interface precisa ser publicada em HTTPS para instalar como aplicativo no iPhone. Abrir index.html como arquivo local não habilita instalação PWA e pode bloquear chamadas de API por restrições do navegador.

ARQUIVOS
index.html - interface e lógica
manifest.webmanifest - metadados PWA
sw.js - cache básico para abrir a interface offline (a geração de respostas ainda exige internet)
