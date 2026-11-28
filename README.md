📡 TrioP2P • Sala Privada

O "Radmin 2.0" direto no navegador — Chat P2P privado e chamadas de vídeo em malha (WebRTC) para até 3 amigos, com autenticação segura via Supabase e suporte a instalação como app (PWA).

🌐 Acesse online: https://ytmig.github.io

✨ Funcionalidades

🔗 Conexão P2P Direta (WebRTC / PeerJS): Comunicação em malha sem servidor intermediário de mensagens, conectando-se automaticamente à sala fixa triop2p-mig-jao-davi.

🔐 Autenticação Segura (Supabase Auth): Login e validação de sessão sem senhas expostas no código-fonte.

💬 Mídia Completa no Chat: Envio de mensagens de texto, detecção automática de links, upload de imagens, imagens por URL e seletor integrado de GIFs.

📹 Chamada de Vídeo P2P: Chamadas de vídeo e áudio em grupo via WebRTC com controles de câmera e microfone, liberadas pelo administrador.

🛡️ Painel de Administração (/admin): Rota exclusiva para o administrador (Mig) gerenciar membros conectados, banir usuários, limpar o histórico da sala, liberar testadores de vídeo e acompanhar logs de auditoria.

💾 Persistência de Mensagens: Salvamento local automático (localStorage) e sincronização opcional na nuvem via Supabase (room_messages).

📱 Instalável como App (PWA): Funciona como aplicativo nativo no Android, iOS e Windows diretamente pelo navegador.

🛠️ Tecnologias Utilizadas

Front-end: HTML5, Tailwind CSS, JavaScript (Vanilla ES6+) e Lucide Icons

Rede P2P & Vídeo: PeerJS (WebRTC DataChannels & MediaStreams)

Autenticação & Banco: Supabase
