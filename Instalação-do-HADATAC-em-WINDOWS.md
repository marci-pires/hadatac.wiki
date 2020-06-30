# Vagrant
Simula dentro do windows como se você estivesse em uma máquina virtual - Gestor da máquina virtual

# Virtual Box
Cria máquinas virtuais para rodar em cima do sistema operacional atual

# HADATAC
Utiliza Ubuntu 16.04LTS (ubuntu/xenial64)


***

# Primeira utilização
Instalar o Vagrant e o Virtual Box

1. VAGRANT - 2.2.9
https://www.vagrantup.com/downloads - instalar levando em consideração o seu sistema operacional (olhe no painel de controle>sistema e segurança>Sistema)

**não reinicie o computador ainda**

2. VIRTUAL BOX
Instalar a versão 6.1.8 (https://www.virtualbox.org/wiki/Download_Old_Builds_6_1) - o Vagrant precisa dessa versão que é a compatível com o Vagrant (https://www.vagrantup.com/docs/providers/virtualbox)

**não reinicie o computador ainda**

3. Criar diretório para o HADATAC

C:\Users\marci>cd\ (voltar a pasta)

C:\>md hadatacvm (

C:\>cd hadatacvm (entrar no diretório)

C:\hadatacvm> 

4. **Reinicie a máquina agora**

5. próximo passo

Abra a central cmd 

`> C:\>cd hadatacvm`

`> C:\hadatacvm>vagrant init ubuntu/xenial64`
`> A `Vagrantfile` has been placed in this directory. You are now`
`> ready to `vagrant up` your first virtual environment! Please read`
`> the comments in the Vagrantfile as well as documentation on`
`> `vagrantup.com` for more information on using Vagrant.`

`> C:\hadatacvm> vagrant up`
 
