# Portfólio de Valério

Site estático bilíngue de produtos digitais e consultoria em tecnologia. HTML, CSS e JavaScript estão em `index.html`. As fotos e as fontes DM Sans ficam em `assets/`, com as respectivas licenças das fontes. Não há etapa de compilação nem dependências externas em tempo de execução.

## Desenvolvimento

Na raiz do repositório, execute `python3 -m http.server 3000 --bind 127.0.0.1`. No navegador, confira a página na porta 3000 e teste os projetos expansíveis, o contato e a navegação por teclado.

O site usa o parâmetro `?lang=en` ou `?lang=pt`, depois a preferência salva e por último o idioma do navegador. Sem JavaScript, exibe português. Ao editar textos, mantenha os pares de elementos com `lang="pt-BR"` e `lang="en"`. O movimento respeita a preferência de redução de animações do sistema.

## Publicação

O GitHub Pages usa o `index.html` na raiz da branch `main`. Para gerar uma cópia opcional com imagens e fontes incorporadas, execute `python3 build_artifact.py`. O script sobrescreve `../artifact.html`, um fragmento para uso em visualizadores de HTML. Ao distribuir as fontes, inclua suas licenças.

## Interações

- As setas e os três indicadores alternam as cenas de produto, automação e retorno. A ilustração é um SVG incorporado à página.
- Cada projeto contém um exemplo local com dados fictícios. Nenhum deles consulta a API publicada ou registra agendamentos.
- O simulador estima o prazo de retorno em meses. A economia líquida mensal equivale às horas poupadas multiplicadas pelo valor da hora, com desconto da manutenção. Se a economia for positiva, o prazo equivale ao investimento dividido pela economia, arredondado para cima em décimos de mês. Não há coleta de dados.
