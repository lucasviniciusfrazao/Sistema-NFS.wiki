<img src="https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/nfs_01.gif" width= "100%"/>


# Introdução

Essa wiki documenta todas as etapas de implementação de um sistema de arquivos NFS proposto pelo professor [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) na disciplina de Sistemas Distribuídos do curso de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz (IFMA). Projeto implementado pelos os discentes do 7º período [Lucas Vinícius Rodrigues Frazão](https://github.com/lucasviniciusfrazao) e [Thiago Figuereredo Da Costa Antunes](https://github.com/thiago-figueredo).

### Mas o que é um Sistema de Arquivos NFS?

NFS (Network File System) é um sistema de arquivos distribuído que utiliza um protocolo baseado em RPC, estabelecendo uma relação cliente/servidor entre a máquina que possui o sistema de arquivos a ser compartilhado e a máquina que acessa esses arquivos.

O NFS é ideal para compartilhar diretórios de arquivos entre vários usuários da mesma rede. Por exemplo, um grupo de pessoas trabalhando no mesmo projeto pode acessar os arquivos desse projeto através de um diretório compartilhado do sistema de arquivos NFS (geralmente chamado de partilha do NFS) montado no diretório /myproject. Para acessar os arquivos compartilhados, o usuário simplesmente vai ao diretório /myproject. Não há necessidade de senhas ou comandos especiais. Os usuários trabalham como se o diretório estivesse em suas máquinas locais, tornando o trabalho mais eficiente e rápido.


## Especificações dos computadores usados

### Lucas

Processador: Intel© Core™ i3-6006U CPU @ 2.00GHz × 2<br>
Memória ram: 16GB<br>
Sistema operacional: Linux Mint 22.04<br>
Disco: SSD Sata 3 480.1 GB<br>
Placa de rede: Gigabit

### Thiago

Processador: Intel i3-1005G1 CPU @ 1.20GHz × 4<br>
Memória ram: 4GB<br>
Sistema operacioal: Linux Mint 22.04<br>
Disco: SSD NVMe 256GB<br>
Placa de rede: Gigabit


# Instalação e Configuração

## No Servidor

### Configuração do Servidor NFS

1. Instale o NFS no servidor:
   ``` sudo apt update
   sudo apt install nfs-kernel-server
   ```
![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_01.png)

2. Crie um diretório para compartilhar via NFS:
   ```
   sudo mkdir -p /var/nfs/general
   sudo chown nobody:nogroup /var/nfs/general
   ```
![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_02.png)

3. Configure as exportações NFS:
   Edite o arquivo `/etc/exports` e adicione a seguinte linha:
   ```
   /var/nfs/general *(rw,sync,no_subtree_check)
   ```
![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_03.png)

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_04.png)

4. Reinicie o serviço NFS:
   ```
   sudo exportfs -a
   sudo systemctl restart nfs-kernel-server
   ```
![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_05.png)

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_06.png)

5. Verifique as exportações:
   ```
   sudo exportfs -v
   ```

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/servidor_07.png)

### Configuração do Cliente NFS

1. Instale o NFS no cliente:
   ```
   sudo apt update
   sudo apt install nfs-common
   ```

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/cliente_01.png)

2. Monte o diretório NFS:
   Crie um ponto de montagem:
   ```
   sudo mkdir -p /mnt/nfs/general
   ```

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/cliente_02.png)

3. Monte o diretório compartilhado do servidor NFS:
   ```
   sudo mount 192.168.1.106:/var/nfs/general /mnt/nfs/general
   ```
   Substitua `192.168.1.106` pelo endereço IP da máquina NFS_Server na rede interna.

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/cliente_03.png)

4. Verifique a montagem:
   ```
   df -h | grep nfs
   ```

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/cliente_04.png)

### Criação de Arquivos de Teste

1. Crie arquivos de teste de vários tamanhos no cliente NFS:
   ```
   dd if=/dev/urandom of=/mnt/nfs/general/file_1MB bs=1M count=1
   dd if=/dev/urandom of=/mnt/nfs/general/file_10MB bs=1M count=10
   dd if=/dev/urandom of=/mnt/nfs/general/file_50MB bs=1M count=50
   dd if=/dev/urandom of=/mnt/nfs/general/file_100MB bs=1M count=100
   dd if=/dev/urandom of=/mnt/nfs/general/file_1GB bs=1G count=1
   dd if=/dev/urandom of=/mnt/nfs/general/file_5GB bs=1G count=5
   dd if=/dev/urandom of=/mnt/nfs/general/file_10GB bs=1G count=10
   ```
![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/cliente_09.png)

![Image](https://github.com/lucasviniciusfrazao/Sistema-NFS/blob/main/cliente_10.png)

# Testes

## Como será testado?

Testaremos nosso sistema NFS usando um cabo *cat5e*, serão transferidos arquivos de aproximadamente 15GB, 5GB, 1GB, 100MB, 50MB, 10MB e 1MB entre o cliente(Lucas) e o servidor(Thiago).

1. Execute o comando `rsync`:
 ```
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_1MB /tmp/
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_10MB /tmp/
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_50MB /tmp/
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_100MB /tmp/
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_1GB /tmp/
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_5GB /tmp/
time rsync -avh --info=progress2 --stats /mnt/nfs/general/file_10GB /tmp/
```

-avh: Opções do rsync para copiar recursivamente (-a), preservar links simbólicos, permissões, etc. (-p), mostrar progresso (-v) e exibir informações detalhadas (-h).
--info=progress2: Mostra o progresso da transferência de arquivo.
--stats: Exibe estatísticas ao final da transferência.
/mnt/nfs/general/file_<SIZE>: Caminho completo do arquivo de origem no diretório NFS montado, substitua <SIZE> pelo tamanho do arquivo.
/tmp/: Caminho completo da pasta de destino.


Abaixo os prints dos testes:

* 1MB
![teste1MB](https://user-images.githubusercontent.com/104470835/204933125-93bfe026-3618-4ed2-9d33-9c639dfa1286.jpg)
* 10MB
![teste10MB](https://user-images.githubusercontent.com/104470835/204933302-2c38b289-53b5-473c-add3-c2ad0f09fc2c.jpg)
* 50MB
![teste50MB](https://user-images.githubusercontent.com/104470835/204933471-7da6d0b6-f16d-46ab-a6b7-2d325d8925fb.jpg)
* 100MB
![teste100MB](https://user-images.githubusercontent.com/104470835/204933577-c02e43b4-ad74-4843-974f-56565abb8a84.jpg)
* 1GB
![teste1GB](https://user-images.githubusercontent.com/104470835/204933685-a5bf7649-93c8-4c51-989f-718f2765dd9d.jpg)
* 5GB
![teste5GB](https://user-images.githubusercontent.com/104470835/204933851-f145fe74-023f-42ff-9018-ec3d21c8eebd.jpg)
* 15GB
![teste15gb](https://user-images.githubusercontent.com/104470835/204933997-8f175ac5-886c-4354-9713-69269c295b49.jpg)

E utilizando o comando `sudo iptraf` no servidor podemos ver a taxa de transferência em Mbps, mostrando que a transferência é em Gigabit:

![Captura de tela de 2022-11-29 14-11-36](https://user-images.githubusercontent.com/104470835/204934552-5f5cf5a8-2d28-4d33-aec8-08b355d08356.jpg)

# Conclusão
A tabela seguinte mostra os resultados, de maneira resumida, que obtivemos:

| Tamanho do Arquivo | Tempo de Transferência(em segundos) | Taxa Média de Transferência(em MB/s) |
|--- |--- |--- |
| 1MB | 00,12 | 39,93 |
| 10MB| 00,23 | 75,49 |
| 50MB| 00,81 | 89,27 |
| 100MB| 01,18 | 89,48 |
| 1GB| 13,66 | 131,56 |
| 5GB| 47,90 | 110,31 |
| 15GB| 145,72 | 110,06 |

Concluímos que todo o nosso sistema NFS obteve uma ótima performance, grande parte por causa dos dispositivos usados e o cabo cat5e.