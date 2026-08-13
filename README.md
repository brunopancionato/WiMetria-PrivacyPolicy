# Política de Privacidade - WiMetria

Última atualização: 13 de agosto de 2026
Versão do aplicativo: 1.0.0

Esta Política de Privacidade explica como o aplicativo **WiMetria** trata dados e permissões necessários para analisar redes Wi-Fi, registrar medições de sinal, organizar ambientes da residência e gerar histórico local.

O aplicativo foi desenvolvido para funcionar, nesta versão, com armazenamento local no próprio dispositivo. Ele não envia automaticamente dados pessoais, dados de rede, histórico, planta da casa ou medições para servidores externos.

## 1. Responsável pelo aplicativo

Responsável pelo tratamento dos dados: **Bruno Xavier**

Contato para dúvidas, solicitações ou exercício de direitos: **bruno.pancionato@gmail.com**

## 2. Resumo do tratamento de dados

O WiMetria utiliza informações técnicas da rede Wi-Fi e medições realizadas pelo usuário para apresentar diagnósticos, histórico e recomendações de melhoria de sinal.

Em resumo:

- Os dados são usados para analisar a qualidade da conexão Wi-Fi.
- As medições e configurações ficam armazenadas localmente no dispositivo.
- O aplicativo não possui anúncios, rastreadores ou telemetria automática nesta versão.
- O compartilhamento/exportação de dados ocorre somente quando o usuário aciona essa função.
- Permissões de localização podem ser solicitadas porque o Android exige essas permissões para leitura e varredura de redes Wi-Fi, não para rastrear deslocamentos do usuário.

## 3. Dados tratados pelo aplicativo

### 3.1 Dados da rede Wi-Fi atual

Quando o dispositivo está conectado a uma rede Wi-Fi, o aplicativo pode ler informações técnicas da conexão, como:

- Nome da rede Wi-Fi, também chamado de SSID.
- Identificador técnico do ponto de acesso, também chamado de BSSID.
- Intensidade do sinal em dBm.
- Frequência da rede em MHz ou faixa equivalente, como 2.4 GHz, 5 GHz ou 6 GHz.
- Canal Wi-Fi.
- Largura do canal.
- Tipo de segurança informado pelo sistema, como WPA2, WPA3 ou rede aberta.
- Velocidade de link informada pelo sistema, quando disponível.
- Estado da conexão.

Esses dados são utilizados para mostrar o resumo da conexão, analisar a força do sinal, indicar qualidade da rede e gerar recomendações.

### 3.2 Dados de redes Wi-Fi próximas

Quando a função de varredura de redes está disponível e autorizada, o aplicativo pode listar redes próximas detectadas pelo dispositivo, incluindo:

- SSID da rede.
- BSSID.
- Intensidade do sinal em dBm.
- Frequência, faixa e canal.
- Tipo de segurança.
- Largura do canal, quando disponível.

Essas informações são usadas para analisar congestionamento de canais, sugerir canais mais adequados e comparar redes próximas. O BSSID e o SSID podem, em alguns contextos, ser considerados dados sensíveis ou capazes de indicar localização aproximada. Por isso, nesta versão, essas informações são tratadas localmente no dispositivo.

### 3.3 Histórico de medições

O aplicativo pode registrar medições feitas pelo usuário, incluindo:

- Data e hora da medição.
- Intensidade do sinal em dBm.
- Qualidade calculada do sinal, como excelente, boa, regular ou ruim.
- Canal e frequência da rede, quando disponíveis.
- Nome do cômodo ou ambiente associado, quando o usuário registrar a medição na planta.
- Dados técnicos adicionais disponíveis no momento da medição.

O histórico permite acompanhar a evolução do sinal ao longo do tempo, comparar ambientes e gerar recomendações.

### 3.4 Planta, ambientes e medições por cômodo

Na funcionalidade de mapa de cobertura, o usuário pode cadastrar ambientes da casa ou local analisado. O aplicativo pode armazenar:

- Nome dos cômodos ou ambientes cadastrados.
- Cor escolhida para cada ambiente.
- Blocos da planta 10x10 associados a cada ambiente.
- Medições de sinal feitas em cada cômodo.
- Indicadores visuais de qualidade de sinal sobre a planta.

Esses dados são definidos pelo próprio usuário e ficam armazenados localmente. Recomenda-se evitar inserir nomes sensíveis nos ambientes caso o usuário pretenda exportar ou compartilhar os dados.

### 3.5 Preferências do aplicativo

O aplicativo pode armazenar preferências locais, como:

- Tema escolhido: claro, escuro ou sistema.
- Idioma escolhido: português ou inglês.
- Configurações de visualização e estado de uso do aplicativo.

Essas preferências são usadas apenas para personalizar a experiência do usuário.

### 3.6 Dados exportados

Quando o usuário aciona a função de exportação, o aplicativo pode gerar um arquivo ou conteúdo simples contendo histórico, medições, informações da planta e dados técnicos relacionados ao Wi-Fi.

O compartilhamento é iniciado pelo usuário por meio dos recursos do Android. Após escolher outro aplicativo, serviço ou destino para envio do arquivo, o tratamento desses dados passa a depender também da política de privacidade do serviço escolhido pelo usuário.

## 4. Dados que o aplicativo não coleta nesta versão

Nesta versão, o WiMetria não coleta nem solicita:

- Nome civil do usuário.
- E-mail, telefone, CPF ou documentos pessoais.
- Contatos.
- Fotos, vídeos ou arquivos pessoais.
- Câmera.
- Microfone.
- Dados de pagamento.
- Conta de usuário ou login.
- Telemetria automática para servidores próprios.
- Publicidade comportamental.
- Rastreamento entre aplicativos.

O aplicativo também não coleta coordenadas GPS para rastrear rotas, deslocamentos ou localização contínua do usuário. As permissões relacionadas à localização são utilizadas porque o Android as exige para permitir acesso a informações de redes Wi-Fi e varreduras próximas.

## 5. Finalidades de uso dos dados

Os dados tratados pelo aplicativo são usados para:

- Identificar a rede Wi-Fi atual.
- Medir a intensidade do sinal.
- Classificar a qualidade do sinal.
- Listar redes próximas detectadas pelo dispositivo.
- Avaliar congestionamento de canais.
- Gerar recomendações de melhoria da conexão.
- Registrar histórico de medições.
- Permitir análise por cômodo ou ambiente.
- Montar uma planta simples de cobertura Wi-Fi.
- Exportar dados quando solicitado pelo usuário.
- Aplicar preferências de tema e idioma.

## 6. Permissões necessárias

O aplicativo pode solicitar ou declarar as seguintes permissões Android:

| Permissão | Finalidade |
| --- | --- |
| `ACCESS_WIFI_STATE` | Ler informações sobre o estado do Wi-Fi, rede atual, intensidade do sinal e dados técnicos da conexão. |
| `CHANGE_WIFI_STATE` | Permitir ações relacionadas ao estado do Wi-Fi quando suportadas pelo sistema, como atualização ou solicitação de nova leitura. O aplicativo não troca a rede do usuário sem ação dele. |
| `ACCESS_NETWORK_STATE` | Verificar se há conexão de rede disponível e identificar o estado geral da conectividade. |
| `ACCESS_FINE_LOCATION` | Necessária em várias versões do Android para obter informações completas de redes Wi-Fi próximas e da rede atual. O aplicativo não usa essa permissão para rastrear coordenadas GPS ou deslocamentos. |
| `ACCESS_COARSE_LOCATION` | Declarada e solicitada em conjunto com a localização precisa porque, no Android 12 e versões posteriores, o sistema não exibe o pedido de permissão se ela vier sozinha. O aplicativo não utiliza a localização aproximada para nenhuma funcionalidade própria. |
| `NEARBY_WIFI_DEVICES` | Necessária em versões recentes do Android para detectar e acessar informações de dispositivos ou redes Wi-Fi próximas, quando aplicável. |

O usuário pode revogar permissões nas configurações do Android. A revogação pode limitar ou impedir funcionalidades como análise da rede atual, busca de redes próximas, canais e medições de sinal.

Nesta versão, o WiMetria não solicita a permissão `INTERNET` e não realiza envio automático de dados para servidores próprios.

## 7. Armazenamento dos dados

Os dados do aplicativo são armazenados localmente no dispositivo, por meio de banco de dados e preferências internas do Android.

Podem ser armazenados localmente:

- Histórico de medições.
- Ambientes cadastrados.
- Blocos da planta associados a ambientes.
- Medições por cômodo.
- Preferências de tema e idioma.

Esses dados permanecem no dispositivo até que o usuário os apague, redefina a planta, limpe o histórico, remova os dados do aplicativo nas configurações do Android ou desinstale o aplicativo.

## 8. Compartilhamento de dados

O WiMetria não compartilha automaticamente dados com terceiros nesta versão.

O compartilhamento pode ocorrer quando o usuário:

- Exporta histórico ou medições.
- Compartilha um arquivo gerado pelo aplicativo.
- Envia dados por outro aplicativo escolhido no Android, como e-mail, mensagens, armazenamento em nuvem ou outro serviço.

Nesses casos, o usuário decide o destino do compartilhamento. O aplicativo escolhido para receber os dados poderá aplicar suas próprias regras de privacidade e segurança.

## 9. Retenção e exclusão

Os dados ficam armazenados enquanto forem necessários para as funcionalidades do aplicativo ou até que o usuário os remova.

O usuário pode:

- Limpar o histórico de medições.
- Redefinir a planta.
- Excluir ou editar cômodos cadastrados.
- Remover medições associadas a ambientes.
- Revogar permissões nas configurações do Android.
- Apagar os dados do aplicativo nas configurações do sistema.
- Desinstalar o aplicativo.

Ao apagar ambientes da planta, os blocos associados são liberados e voltam ao estado padrão. Ao limpar o histórico, os registros locais de medições são removidos.

## 10. Segurança

O aplicativo utiliza o armazenamento interno do Android, que fica protegido pelo isolamento padrão do sistema operacional entre aplicativos.

Para maior segurança:

- Mantenha o dispositivo protegido por senha, PIN, biometria ou outro mecanismo de bloqueio.
- Evite exportar dados para serviços ou pessoas não confiáveis.
- Lembre-se de que arquivos exportados deixam de estar sob controle exclusivo do aplicativo.
- Revise nomes de redes, BSSID, cômodos e medições antes de compartilhar dados.

## 11. Direitos e controles do usuário

O usuário pode exercer controle sobre seus dados diretamente no aplicativo ou no Android.

Entre os controles disponíveis estão:

- Visualizar medições e histórico.
- Exportar dados.
- Limpar histórico.
- Redefinir planta.
- Editar ou excluir ambientes.
- Alterar idioma.
- Alterar tema.
- Revogar permissões do aplicativo.
- Apagar dados do aplicativo nas configurações do sistema.

Caso deseje solicitar informações adicionais sobre privacidade, o usuário pode entrar em contato pelo canal indicado nesta política.

## 12. Crianças e adolescentes

O aplicativo não é direcionado especificamente a crianças. Ele não solicita cadastro, identificação pessoal ou dados de contato. Caso o aplicativo seja usado por menores de idade, recomenda-se acompanhamento de responsável.

## 13. Transferência internacional de dados

Nesta versão, o WiMetria não realiza transferência automática de dados para servidores externos ou internacionais.

Se o usuário exportar e compartilhar dados por aplicativos de terceiros, esses serviços podem armazenar ou transferir dados conforme suas próprias políticas.

## 14. Alterações nesta política

Esta Política de Privacidade pode ser atualizada para refletir mudanças no aplicativo, novas funcionalidades, alterações legais ou melhorias de transparência.

Quando houver atualização relevante, a data de última atualização será alterada.

## 15. Observação importante

Esta política descreve o funcionamento previsto do WiMetria nesta versão. Antes de publicar o aplicativo em lojas oficiais ou distribuí-lo amplamente, recomenda-se revisar este documento com um profissional jurídico, especialmente para adequação completa às leis de proteção de dados aplicáveis e às exigências da plataforma de distribuição.
