// 1. BANCO DE DADOS (Simulação das receitas que vão aparecer no blog)
const receitas = [
    {
        id: 1,
        categoria: "Salgados",
        titulo: "O Hambúrguer Caseiro Perfeito",
        tempo: "20 minutos",
        ingredientes: [
            "800g de carne moída (fraldinha ou acém)",
            "4 fatias de queijo prato ou cheddar",
            "4 pães de hambúrguer",
            "Sal e pimenta-do-reino a gosto"
        ],
        preparo: [
            "Modele a carne em 4 discos iguais.",
            "Sele as metades dos pães na frigideira com manteiga.",
            "Grelhe a carne em fogo bem alto por 3 minutos de cada lado, adicionando o queijo no final."
        ]
    },
    {
        id: 2,
        categoria: "Doces",
        titulo: "Mousse de Chocolate de 3 Ingredientes",
        tempo: "15 minutos",
        ingredientes: [
            "200g de chocolate meio amargo",
            "1 caixinha de creme de leite (200g)",
            "3 claras de ovo batidas em neve"
        ],
        preparo: [
            "Derreta o chocolate e misture com o creme de leite.",
            "Bata as claras em neve bem firmes.",
            "Incorpore as claras ao chocolate delicadamente e leve à geladeira por 3 horas."
        ]
    }
];

// 2. APLICAÇÃO DE ESTILOS (CSS injetado via JavaScript)
const estilo = document.createElement('style');
estilo.textContent = `
    body { font-family: sans-serif; background-color: #faf6f0; color: #332c25; margin: 0; padding: 20px; }
    header { text-align: center; margin-bottom: 40px; }
    header h1 { color: #c85a32; font-family: Georgia, serif; }
    .container { max-width: 700px; margin: 0 auto; }
    .post { background: white; border: 1px solid #e6dfd5; padding: 25px; border-radius: 8px; margin-bottom: 30px; }
    .cat { color: #c85a32; text-transform: uppercase; font-size: 0.8rem; font-weight: bold; }
    h2 { font-family: Georgia, serif; margin: 5px 0; }
    .tempo { font-size: 0.9rem; color: #706558; margin-bottom: 15px; }
    .secao { background: #fdfcfb; padding: 15px; border-left: 4px solid #c85a32; margin-top: 15px; }
    h3 { margin-top: 0; color: #c85a32; }
    ul, ol { padding-left: 20px; }
    li { margin-bottom: 5px; }
`;
document.head.appendChild(estilo);

// 3. CONSTRUÇÃO DA ESTRUTURA E LAYOUT (HTML dinâmico)
const container = document.createElement('div');
container.className = 'container';

// Criando o Cabeçalho
const header = document.createElement('header');
header.innerHTML = `
    <h1>Sabor & Prosa</h1>
    <p>Blog de receitas gerado dinamicamente com JavaScript</p>
`;
container.appendChild(header);

// Renderizando as receitas na tela usando Loops
receitas.forEach(receita => {
    const artigo = document.createElement('article');
    artigo.className = 'post';

    // Montando a lista de ingredientes
    const listaIngredientes = receita.ingredientes.map(ing => `<li>${ing}</li>`).join('');
    
    // Montando a lista de preparo
    const listaPreparo = receita.preparo.map(passo => `<li>${passo}</li>`).join('');

    artigo.innerHTML = `
        <span class="cat">${receita.categoria}</span>
        <h2>${receita.titulo}</h2>
        <div class="tempo">Tempo de preparo: ${receita.tempo}</div>
        
        <div class="secao">
            <h3>Ingredientes</h3>
            <ul>${listaIngredientes}</ul>
        </div>
        
        <div class="secao">
            <h3>Modo de Preparo</h3>
            <ol>${listaPreparo}</ol>
        </div>
    `;
    
    container.appendChild(artigo);
});

// Coloca tudo o que foi criado dentro da página web (body)
document.body.appendChild(container);