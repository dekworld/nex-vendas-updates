# NEX Ventas — avisos de atualização

Registro público de versões já liberadas no teste interno da Google Play. Não contém código-fonte, APKs, credenciais ou dados comerciais.

`android-internal.json` informa versão NEX, código Android, data de publicação e a página oficial do aplicativo. O app consulta este arquivo em segundo plano e mostra um aviso opcional. Acesso ao teste depende do convite e da conta Google cadastrada.

Atualizar este registro somente depois de conferir a disponibilidade da versão no Play Console. Uma compilação ou envio ao GitHub, por si só, não significa publicação na Google Play. Não publicar versões futuras, links de APK ou dados privados neste repositório.

## NEX Produtos — iOS/iPadOS TestFlight

`produtos-ios-testflight.json` contém somente versão/build já disponíveis no grupo externo existente, compatibilidade mínima, datas e link oficial do TestFlight. O aplicativo1.19.0 ou posterior verifica no login, sem bloquear a entrada. Instalações anteriores precisam primeiro atualizar pelo TestFlight.

Publicar somente depois de confirmar **Em testes** externamente. Upload, teste interno e Aguardando revisão não autorizam anúncio. A validade nunca ultrapassa90dias desde o upload; usar prazo conservador quando o portal não mostrar a hora exata. Para retirar um anúncio, preservar schema/bundle_id/channel e definir `release: null`. A confirmação local pode durar até24h; falhas não renovam esse prazo. Não incluir notas privadas, identificadores de testers, credenciais ou pacotes. O link não instala nada automaticamente; a Apple confirma elegibilidade/disponibilidade.

Este arquivo é independente de `android-internal.json`; não alterar o anúncio do NEX Vendas ao atualizar NEX Produtos. Não há publicação automática nem coleta de dados dos operadores.
