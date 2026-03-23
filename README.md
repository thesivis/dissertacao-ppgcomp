Modelo de Teses e Dissertações IC/UFMT baseado no ICMC/USP
=================

Este modelo visa atender as exigências dos Programas de Pós-Graduação do Instituto de Ciências Matemáticas e de Computação. As normas principais estão baseadas na ABNT, com algumas adaptações em relação aos estilos dos capítulos, capa e folhas de rostos.

O requisito básico para utilização da classe **_ic_** é criar um documento desta classe com o comando
`\documentclass[@parameters]{ic}` e ter, no diretório de trabalho, o arquivo *ic.cls* presente. Entretanto, recomenda-se fortemente manter a estrutura de diretório inicial fornecida por este modelo. 

Para que o documento esteja em conformidade com as normas exigidas pelo programa de Pós-Graduação, o **projeto deve ser compilado utilizando *XeLaTeX* ou *LuaLaTeX***. Esse processo de compilação é necessário para que as fontes externas utilizadas para gerar a capa sejam incluídas.

Os parâmetros possíveis utilizados pelo `\documentclass` são:
- **[mestrado]** Identifica o curso ao qual o aluno pertence;
- **[french, spanish, english, brazil]** Adiciona o idioma para correta hifenização correta no documento. Os idiomas bases para o modelo (português e inglês) não precisam ser declarados.
