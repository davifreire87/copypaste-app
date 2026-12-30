<p align="center">
  <a href="https://davifreire87.github.io/copypaste-app/"><img src="arte/capa.svg" alt="Desenho em 8 bits: um texto, uma foto e um arquivo saltam de um Mac para um computador com Windows" width="100%"></a>
</p>

<h1 align="center">Copie no Mac. Cole no Windows.</h1>

<p align="center">E vice-versa. Textos, imagens e arquivos vão direto de um computador seu para o outro, pela rede da sua casa.</p>

<p align="center">
  <a href="https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe"><b>⬇ Baixar para Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste-mac.tar.gz"><b>⬇ Baixar para Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://davifreire87.github.io/copypaste-app/">Conhecer na página</a>
</p>

## Como funciona

<img src="arte/passos.svg" alt="Três passos: abrir nos dois computadores, digitar o código de 6 números, copiar e colar" width="100%">

1. **Abra nos dois computadores.** Só aparece um ícone, perto do relógio no Windows e no alto da tela no Mac.
2. **Digite o código, uma vez só.** Em um, clique no ícone › `Mostrar código`. No outro, em `Entrar em um grupo…`.
3. **Copie em um, cole no outro.** Com os atalhos de sempre. O app nunca cola por você.

## O que vai de um para o outro

| Você copia | O que acontece |
|---|---|
| Texto | Chega sozinho, sem formatação (negrito, cores) |
| Imagem, captura de tela | Chega sozinha, até 50 MB |
| Arquivos, até 100 MB no total | Chegam sozinhos |
| Arquivos maiores | Clique em `Receber` no menu do ícone |
| Pastas | Não vão. Compacte antes, ou copie os arquivos de dentro |

## Os avisos que vão aparecer, e o que fazer

O copypaste ainda não tem assinatura digital, que é paga. Por isso o Windows e o Mac desconfiam dele na primeira vez. É a proteção deles funcionando. **Só continue se você baixou o app desta página.**

### No Windows

<table>
<tr>
<td width="50%" valign="top">
<img src="arte/alerta-smartscreen.svg" alt="Aviso azul do Windows" width="100%">
<br><b>O Windows protegeu o computador</b>
<br><br>O app não tem assinatura, e o Windows ainda não o conhece.
<br><br><b>O que fazer:</b> clique em <b>Mais informações</b> e em <b>Executar assim mesmo</b>.
</td>
<td width="50%" valign="top">
<img src="arte/alerta-firewall.svg" alt="Pergunta do firewall" width="100%">
<br><b>O firewall pergunta se o app pode usar a rede</b>
<br><br>O app precisa receber o que vem do outro computador.
<br><br><b>O que fazer:</b> marque só <b>Redes privadas</b> e clique em <b>Permitir</b>.
</td>
</tr>
</table>

O navegador também pode dizer que o arquivo não é baixado com frequência: escolha **Manter**. Se o **Controle Inteligente de Aplicativos** estiver ligado, o Windows 11 pode bloquear o app sem dar opção. Não recomendamos desligar essa proteção só por causa dele.

### No Mac

<table>
<tr>
<td width="50%" valign="top">
<img src="arte/alerta-gatekeeper.svg" alt="Aviso do Mac sobre app sem assinatura" width="100%">
<br><b>O Mac diz que não pode verificar o app</b>
<br><br>Ele não foi assinado pela Apple.
<br><br><b>O que fazer:</b> clique em <b>OK</b>, nunca em <b>Mover para o Lixo</b>. Depois, em <b>Ajustes do Sistema</b> › <b>Privacidade e Segurança</b>, clique em <b>Abrir Mesmo Assim</b>.
</td>
<td width="50%" valign="top">
<img src="arte/alerta-chaves.svg" alt="Pedido de senha das Chaves" width="100%">
<br><b>O copypaste quer usar as Chaves</b>
<br><br>É o cofre do Mac, onde fica a chave do seu grupo. Quem pede a senha é o Mac, e o app não a vê.
<br><br><b>O que fazer:</b> digite a senha do seu usuário e clique em <b>Permitir Sempre</b>.
</td>
</tr>
</table>

Outros dois podem aparecer:

- **Itens de início:** o Mac avisa que o copypaste vai abrir junto com o sistema. Para desligar, desmarque `Abrir com o sistema` no menu do ícone.
- **Rede local**, no macOS 15 ou mais novo: clique em **Permitir**, ou os computadores não se acham.

**A cada versão nova**, os avisos do Mac podem voltar uma vez. Sem assinatura, ele trata cada versão como um app diferente.

### Os avisos do próprio copypaste

Quando algo precisa de atenção, o ícone vira um **!**, e a primeira linha do menu diz o que houve. Os mais comuns:

| No menu | O que fazer |
|---|---|
| `Cópia grande demais: não foi enviada` | Textos e imagens vão até 50 MB. Salve em um arquivo e copie o arquivo |
| `Pastas não são enviadas` | Compacte a pasta, ou copie os arquivos de dentro |
| `Atualize o copypaste em:` | Instale a mesma versão em todos |
| `Sem acesso ao cofre do sistema` | Saia do app, abra de novo e permita o acesso às Chaves |

## Segurança

<img src="arte/seguranca.svg" alt="Um Mac e um computador com Windows ligados direto, com um cadeado no caminho" width="100%">

- **Direto entre os seus computadores.** Sem conta e sem servidor: nada passa pela internet.
- **Criptografado no caminho.** Quem está na mesma rede, fora do seu grupo, não lê o que você copia.
- **O código vale 2 minutos**, serve uma vez e é cancelado depois de 3 erros.
- **Sem histórico.** Os arquivos recebidos ficam em uma pasta temporária, esvaziada quando você abre ou sai do app.

> **Atenção com senhas:** tudo o que você copia vai para os computadores do grupo, inclusive senhas. Clique em `Pausar` antes de copiar algo que não deva ir. O app não passou por auditoria de segurança externa.

## Perguntas comuns

<details><summary><b>Funciona no meu computador?</b></summary><br>No Windows 11 de 64 bits e em Macs com processador Intel e macOS 13 ou mais novo. Ainda não testamos em Macs com chip da Apple (M1 em diante).</details>
<details><summary><b>Os computadores não se acham. E agora?</b></summary><br>Confira se os dois estão na mesma rede, e não em uma rede de visitantes. No Windows, a rede precisa estar como <b>Rede privada</b>, e o copypaste, permitido no firewall. Os dois também precisam da mesma versão do app.</details>
<details><summary><b>Colei e veio o que estava copiado antes.</b></summary><br>O arquivo ainda estava chegando. Espere um instante e cole de novo.</details>
<details><summary><b>Posso usar em mais de dois computadores?</b></summary><br>Sim. Pareie cada um com qualquer computador que já esteja no grupo, e ele passa a falar com todos.</details>
<details><summary><b>Perdi um computador. O que faço?</b></summary><br>Clique em <code>Recomeçar grupo…</code> em um dos que ficaram e pareie os outros de novo com ele.</details>

---

Os aplicativos prontos estão nas [versões publicadas](https://github.com/davifreire87/copypaste-app/releases). O código-fonte não é público. As bibliotecas de terceiros usadas no app e suas licenças estão em [LICENCAS-DE-TERCEIROS.txt](LICENCAS-DE-TERCEIROS.txt).

<sub>Mac é marca da Apple Inc. Windows é marca da Microsoft. O copypaste não tem ligação com nenhuma das duas.</sub>
