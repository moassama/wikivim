# Erro de Boot - Dracut >=111 (hostonly_cmdline)

A partir da versão 111, o Dracut desativou por padrão o 'hostonly_cmdline'. 
Ele NÃO embuti mais os parâmetros do HD (`root=`) no initramfs automaticamente.

Se o sistema usar o GRUB de outra distro (ex: Void Linux) em dual-boot,
o Gentoo vai dar Kernel Panic ao reiniciar se não for corrigido.

## Como corrigir antes de gerar o initramfs:
Forçar o comportamento antigo criando o arquivo de compatibilidade:

```bash
echo 'hostonly_cmdline="yes"' > /etc/dracut.conf.d/90-compat.conf# Erro de Boot - Dracut >=111 (hostonly_cmdline)

A partir da versão 111, o Dracut desativou por padrão o 'hostonly_cmdline'. 
Ele NÃO embuti mais os parâmetros do HD (`root=`) no initramfs automaticamente.

Se o sistema usar o GRUB de outra distro (ex: Void Linux) em dual-boot,
o Gentoo vai dar Kernel Panic ao reiniciar se não for corrigido.

## Como corrigir antes de gerar o initramfs:
Forçar o comportamento antigo criando o arquivo de compatibilidade:

```bash
echo 'hostonly_cmdline="yes"' > /etc/dracut.conf.d/90-compat.conf
Edite o arquivo:

nvim nano /usr/share/wayland-sessions/hyprland.desktop
Troque:
Exec=/usr/bin/start-hyprland
Por:
Exec=dbus-run-session /usr/bin/start-hyprland

CORRIGE O THUNAR!
mkdir -p ~/.local/share/wayland-sessions
cp /usr/share/wayland-sessions/hyprland.desktop \
   ~/.local/share/wayland-sessions/

https://wiki.gentoo.org/wiki/Genlop   =>   genlop watch compilation  
💀 com as malditas cores no redcore!!!  => /opt/redcore-build/conf/intel/portage/make.conf/00-generic.conf
emerge --info  
ebuild env  
equery U pkg  =>  show use flags all used and possible
https://forums.gentoo.org/viewtopic-t-1159339-highlight-chromium.html  => erro na compilação do chromium  
https://www.vivaolinux.com.br/etc/makeconf-3/  abfneto config do make.conf  
https://www.reddit.com/r/Gentoo/comments/7zw0jn/estimated_compilation_time/  => script com tempo estimado de compilação  
https://www.vivaolinux.com.br/dica/Eliminando-a-necessidade-do-qtwebengine-no-Gentoo  => qtweb do inferno  
https://fitzcarraldoblog.wordpress.com/2021/03/09/removing-qtwebengine-from-a-gentoo-linux-installation/  removendo qtweb  

https://wiki.gentoo.org/wiki/Equery  => eqery wiki 
CONFIGURANDO AS FONTES DESSA BAGAÇA!
no void links simbolicos quebrados em  
/etc/fonts/conf.d  
apontando para  
/usr/share/fontconfig/conf.avail/
10-scale-bitmap-fonts.conf
60-generic.conf
45-generic.conf
# https://bbs.archlinux.org/viewtopic.php?id=272771 => configurando o pad
# https://bbs.archlinux.org/viewtopic.php?id=272771 =>  configurando o pad
https://superuser.com/questions/1527648/enable-track-pad-tapping-in-awesome-wm  => configurando pad    
https://www.x.org/archive/X11R7.5/doc/man/man4/synaptics.4.html  =>  
URXVT
https://github.com/janoamaral/Xresources-themes  => themas para o xresources? 🤔  
https://www.google.com/search?q=urxvt+emoji&oq=urxvt+emoji&aqs=chrome.0.69i59j0i22i30l2j0i15i22i30j0i10i15i22i30j0i22i30j69i60j69i61.3818j0j4&sourceid=chrome&ie=UTF-8  
https://github.com/esphen/dotfiles/blob/master/.Xresources  
https://forums.gentoo.org/viewtopic-t-1070460-start-0.html  
http://fmatrm.if.usp.br/cgi-bin/man/man2html?urxvt+7  
https://github.com/saitoha/rxvt-unicode-sixel/blob/feature-sixel/README.FAQ  
https://gitlab.freedesktop.org/xorg/lib/libxft/-/merge_requests/1  
https://gitlab.freedesktop.org/mawww/libxft/-/tree/bgra-glyphs  
https://github.com/stove-panini/fontconfig-emoji  
https://www.google.com/search?q=urxvt+emoji&sxsrf=ALiCzsaPXZGmFxsBjTGENQq2bZSoDTiXHQ:1669054811538&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjX25vZ8b_7AhU8rJUCHT03AFoQ_AUoAXoECAIQAw#imgrc=hlpMqdjZdUNmaM  
:


https://wiki.gentoo.org/wiki/OpenRC_to_systemd_Cheatsheet  openrc  

[ebuild  rR    ] kde-plasma/powerdevil-6.4.4:6::gentoo  USE="filecaps handbook -brightness-control -debug -test" 0 KiB
ver esse brightness-control

https://wiki.gentoo.org/wiki/List_of_software_for_Wayland#Status_bars  listas de programas wayland   
https://github.com/LBCrion/sfwbar?tab=readme-ov-file  barra para o haypland  
https://wiki.hypr.land/Getting-Started/Preconfigured-setups/  hyperland  layouts preconfigurados  
https://github.com/Hyde-project/hyde   bonito este  


# COMO DESINSTALAR E AINDA GERA VARIAS INFOS!
root@192 /h/moacir# emerge --ask --depclean swaylock-effects

4
Calculating dependencies... done!
>>> Calculating removal order...

>>> These are the packages that would be unmerged:

 gui-apps/swaylock-effects
    selected: 1.7.0.0 
   protected: none 
     omitted: none 

All selected packages: =gui-apps/swaylock-effects-1.7.0.0

>>> 'Selected' packages are slated for removal.
>>> 'Protected' and 'omitted' packages will not be removed.

Would you like to unmerge these packages? [Yes/No] y
Sorry, response '4y' not understood. [Yes/No] y
>>> Waiting 5 seconds before starting...
>>> (Control-C to abort)...
>>> Unmerging in: 5 4 3 2 1
>>> Unmerging (1 of 1) gui-apps/swaylock-effects-1.7.0.0...
Packages installed:   1495
Packages in world:    124
Packages in system:   50
Required packages:    1495
Number removed:       1

 * GNU info directory index is up-to-date.

 * IMPORTANT: config file '/etc/locale.gen' needs updating.
 * See the CONFIGURATION FILES and CONFIGURATION FILES UPDATE TOOLS
 * sections of the emerge man page to learn how to update config files.



root@localhost /h/m/Documentos# mount -t ntfs3 -o ro /dev/sda5 /mnt/win  salva o trans?????  

