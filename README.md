# Invest Paraguay Connect — Vite

Projeto corporativo responsivo em português, espanhol e inglês, convertido da landing page HTML original para Vite (JavaScript puro).

## Executar localmente
Requer Node.js 20.19+ ou 22.12+.

```bash
npm install
npm run dev
```
Abra o endereço exibido no terminal.

## Produção
```bash
npm run build
npm run preview
```
Publique o conteúdo da pasta `dist/` em uma hospedagem estática. O projeto usa base relativa para funcionar também em subpastas.

## Estrutura
- `index.html`: estrutura e conteúdo inicial em português.
- `src/style.css`: identidade visual e layout responsivo.
- `src/main.js`: traduções PT/ES/EN, navegação e formulário WhatsApp.
- `public/assets/`: logo e banner extraídos do HTML original.
- `vite.config.js`: configuração do Vite.

## Contato
O formulário abre o WhatsApp no número 595992160585, definido em `src/main.js`. Confirme o número antes de publicar. Não há backend nem armazenamento de leads; a mensagem precisa ser enviada pelo visitante no WhatsApp.

## Personalização
Edite o objeto `copy` em `src/main.js` para atualizar os três idiomas. Os atributos `data-i18n` em `index.html` identificam os textos.
