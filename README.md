# Nefro Pediatria — versão inicial 1.0

Aplicação web estática para ferramentas de apoio à nefrologia pediátrica. Os cálculos são feitos no navegador.

## Módulos incluídos
- Formatador inicial de exames laboratoriais (heurístico; requer revisão humana).
- Superfície corporal pela fórmula de Costeff.
- TFGe: Schwartz bedside 2009 e CKiD U25 por creatinina, cistatina C e média dos dois.
- Balanço hídrico por 6h, 12h, 24h ou período personalizado.
- Conversor de unidades laboratoriais frequentes.
- Cálculo de dose em mg/kg/dia, mg/dose e mL/dose.
- Diurese em mL/kg/h.
- Relação proteína/creatinina urinária.

## Publicar no Cloudflare Workers

### Requisitos
- Conta Cloudflare.
- Node.js instalado no computador.
- Terminal/Prompt de Comando.

### Passos
1. Extraia o ZIP para uma pasta.
2. Abra o terminal nessa pasta.
3. Execute `npm install`.
4. Execute `npx wrangler login` e autorize o acesso no navegador.
5. Execute `npm run deploy`.
6. Siga o endereço `*.workers.dev` exibido no terminal.

O arquivo `wrangler.toml` configura o Worker e a pasta `public` como assets estáticos.

## Observações clínicas e limitações
- CKiD U25 implementado para idades de 1 a 25 anos. A equação de creatinina requer altura em cm e creatinina em mg/dL; a de cistatina C requer mg/L. Creatinina em µmol/L é convertida por divisão por 88,4. A estimativa combinada é a média aritmética das duas estimativas.
- Schwartz bedside: 0,413 × altura (cm) / creatinina (mg/dL); o app limita a apresentação usual a 1–16 anos.
- Costeff: SC (m²) = (4 × peso em kg + 7) / (peso em kg + 90).
- O balanço hídrico fica apenas na memória da aba e é apagado ao recarregar/fechar a página. Não há banco de dados ou identificação de pacientes.
- O formatador de exames é uma primeira versão heurística, não um parser clínico validado. Pode não interpretar corretamente todos os formatos de exportação, diferenciais leucocitários, urina ou culturas. Ele deve ser testado com laudos reais desidentificados e revisado linha a linha antes do uso. Não descarta intencionalmente o texto original quando não reconhece o conteúdo.
- Conversões de unidades são apresentadas para conferência; confirme unidade e método do laboratório.
- Esta ferramenta não substitui protocolos institucionais, validação laboratorial, julgamento clínico ou avaliação médica.

## Referências das equações
- NIDDK — eGFR equations for children, adolescents and young adults: https://www.niddk.nih.gov/research-funding/research-programs/kidney-clinical-research-epidemiology/laboratory/glomerular-filtration-rate-equations/children-adolescents-young-adults
- NIDDK — eGFR calculators: https://www.niddk.nih.gov/health-information/professionals/clinical-tools-patient-management/kidney-disease/laboratory-evaluation/estimated-gfr-calculators/adults-pediatrics
