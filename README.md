Reflexão

Qual a diferença entre o roteamento tradicional do HTML (vários arquivos .html) e o roteamento de uma SPA com React Router?

No HTML tradicional cada página é um arquivo separado, e a cada clique o navegador busca a página nova no servidor e recarrega tudo.

Numa SPA existe só um index.html. O React Router lê a URL e troca apenas o componente da página, sem recarregar o navegador. Por isso a navegação fica mais rápida, e partes como a NavBar não precisam ser carregadas de novo.
