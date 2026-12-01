Marcio, apliquei no internet (caddeapllx2854): o JBoss estava subindo sem o file.encoding, rodando no default UTF-8 — era isso que quebrava o login no pos=103. Adicionei -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1 e reiniciei; confirmei no processo que agora está file.encoding=ISO-8859-1. Pode testar o login com o usuário do convênio "8ª REGIÃO - PARÁ E AMAPÁ" que o pos=103 não deve mais aparecer. Já vou commitar na esteira pra persistir.

Me avisa o resultado do teste de login que a gente fecha essa frente.
