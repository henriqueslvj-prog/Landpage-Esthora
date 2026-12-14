# Landing page do Esthora

Site estático (HTML + imagens), sem build. Abra o `index.html` no navegador para ver.

## Arquivos
- `index.html` — a página inteira (estilos e scripts dentro do arquivo)
- `assets/esthora-simbolo.png` — símbolo dourado (fundo transparente)
- `assets/esthora-icone.png` — ícone do app (512×512)
- `assets/favicon-32.png`, `assets/apple-touch-icon.png` — ícones da aba e do iPhone
- `assets/og-image.png` — imagem de compartilhamento (WhatsApp, Instagram, etc.)

## Antes de publicar: endereço do sistema
Todos os botões "Teste grátis" e "Entrar" vão para o endereço definido no início do script, perto do fim do `index.html`:

    var APP_URL = 'https://esthora.site/';

Hoje o login do sistema está em esthora.site. Se a landing passar a ocupar esthora.site,
mova o sistema para outro endereço (ex.: app.esthora.site) e troque só essa linha.

## Publicar na Vercel
1. Crie um repositório novo no GitHub com o conteúdo desta pasta (index.html na raiz).
2. Na Vercel: Add New → Project → importe o repositório. Framework: "Other". Sem comando de build.
3. Em Settings → Domains, adicione o domínio desejado.

## Valores e prévias
- Preços dos planos: os mesmos do sistema (Essencial R$ 39,90 / R$ 399; Profissional R$ 69,90 / R$ 699; Clínica R$ 149,90 / R$ 1.499). Ficam no bloco "planos" do script.
- Nomes de clientes e valores nas prévias do sistema são fictícios, apenas ilustrativos.
