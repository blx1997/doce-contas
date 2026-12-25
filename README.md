# Doce Contas — site

Site público do **Doce Contas** (programa de custo e preço para confeitarias,
restaurantes e quem vende comida): https://blx1997.github.io/doce-contas/

- `index.html` + `estilo.css`: página principal. Os botões de baixar leem o
  `versao.json` da pasta pública `atualizacoes` do Supabase, então apontam sempre
  para a última versão do instalador (Windows) e do APK (Android).
- `termos.html` e `privacidade.html`: gerados a partir de
  `lib/legal/documentos_legais.dart` do programa (mesmo texto que aparece no app).
- `img/`: prints reais do programa (capturas geradas pelos testes) e logo/mascote.
- `fontes/`: Nunito (SIL Open Font License, ver `fontes/OFL.txt`).
