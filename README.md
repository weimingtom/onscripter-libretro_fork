# onscripter-libretro_fork
[WIP] My onscripter-libretro fork, **NOTE, the latest version original code see: **     
https://github.com/YuriSizuku/OnscripterYuri/tree/master/src/onsyuri_libretro  

**Status:**   
NOTE: As you can see, there are tons of bugs in ONScripter and ONScripter-jh. Although I like them and they are awesome, I have to say, I think it is more than PPSSPP's bugs.      
NOTE: Sadly my current build onscripter_libretro.so GBK version (I call it onscripter_jh_libretro) is worse than the official version (like MIYOO FLIP), some games will crash.  
Tested under xubuntu 20 64bit, and may be tested well under MIYOO A30 and MIYOO Mini Plus (32bit), RG28XX (32bit), Android 12 (Redmi 12C, 32 and 64bit), Windows 10 (32 and 64bit), Trimui Smart Pro and Trimui Brick (64bit), R36S (64bit), RGB10X (64bit), Waveshare GPM280Z2 (Retropie, 32bit)  
Cmake compiling is not availabe yet, use make instead.  

Test binary files (not stable, buggy, different from the versions of other peoples or official ones):  
https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_20250426   
https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_20250308  
https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_20250209  
https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_20241123  
(old) https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_jh_joypad_20240724  

It may be used well for MIYOO A30 (open 0.txt as content using RetroArch32) and MIYOO MINI Plus (only for .sh script running with ra32, or change settings to show menu 'Load Content'), not very sure.  

RG28XX and RGB10X and R36S have their own prebuilt good onscripter_libretro.so files (Closed sources ? May be built from YuriSizuku/OnscripterYuri, not sure), but it can be replaced with my build .so file, something will be wrong about key mapping.  

**Branches:**   
* onscripter-libretro is the SDL1.2 branch, old code, buggy and available, removed by author            
* onsyuri_libretro is the SDL2 branch, latest code, only runnable and tested in Xubuntu 20, merged into other project by author      

**NOTE:**  
The original code seems be merged into Onscripter Yuri, Commits on Oct 8, 2024    
https://github.com/YuriSizuku/OnscripterYuri/tree/master/src/onsyuri_libretro    
https://github.com/YuriSizuku/OnscripterYuri/commits/b3aad4f7ced52861fcf570a87d92cfb43522069e/  
ONScripter Yuri 0.7.4+1, onsyuri  
https://github.com/YuriSizuku/OnscripterYuri/blob/master/src/onsyuri_libretro/onsyuri_libretro.info  

**Onscripter-yuri build, WIP**  
Onsyuri Test binary files (not stable very much):  
(All platforms alpha) https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_yuri_20250521  
(alpha) https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_yuri_20250426   
(alpha test) https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_yuri_20241219    
https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_20241123   
(old) https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/build_yuri_android_20241113   
```
我测试过，onsyuri_libretro这个新代码库（相当于onscripter_libretro的SDL2版），目前的研究结果是：
（1）PC、安卓和ARM版都可以编译，但Windows版暂时还不能编译（SDL2代码暂时编译不了）
（2）手头上大部分掌机都能跑onsyuri新核心，但trimui smart pro和rg28xx不行
（trimui smart pro是我编译安卓版之前可以编译运行，但后来编译安卓版后就不行）。
我有时间会把目前修改的代码开源到gh上
2024/11/21:目前上述问题都已修复，未测试
2025/05/13:可能刷TRIMUI SMART PRO的crossmix os的系统升级包(会顺便升级固件到最新版)
可以修复这个SDL_HINT_AUDIODRIVER的无声音bug,
所以暂时不加上这个patch,但安全起见最好封死这个问题


trimui smart pro声音问题修复方法：  
（见下面driver_name = NULL;消除全局变量对SDL底层驱动的干扰，避免听不到声音）  
**（TODO: 注意，这些修改可能因为合并最新版onsyuri导致被回滚了，当前版本还没恢复）**：  

上次我编译的onsyuri_libretro，关于trimui smart pro
和rg28xx无法加载这个核心，我改了一下，似乎又能用了，
虽然trimui无声音问题仍然未解决。rg28xx我是删了核心重新安装就正常，
不清楚是不是info文件没读对（也可能是因为我重新编译过so的原因）。
至于trimui之前无法加载核心so，
应该是因为我改了SDL2的pthread部分代码导致的，
改回去就没问题了，至于声音，可能是因为dsp设备有问题，
但不确定具体位置。这部分修改代码未提交，
我只提交了测试so文件和一些patch说明

deps/SDL/src/audio/SDL_audio.c  
need to change VIDEODRIVER=NULL
see SDL_HINT_AUDIODRIVER  
see https://github.com/weimingtom/onscripter-libretro_fork/commit/84464c45672085387df8269c648fdaa4ad160a5c
see https://github.com/weimingtom/onscripter-libretro_fork/blob/84464c45672085387df8269c648fdaa4ad160a5c/onsyuri_libretro/deps/SDL/src/video/SDL_video.c
    /* Select the proper video driver */
    video = NULL;
    if (!driver_name) {
        driver_name = SDL_GetHint(SDL_HINT_VIDEODRIVER);
    }
#if BUILD_ALL_LOG
if (driver_name) {
	SDL_SetError("<<<<<<BUILD_ALL_LOG SDL_VideoInit driver_name is %s, change to NULL\n", driver_name);
} else {
	SDL_SetError("<<<<<<BUILD_ALL_LOG SDL_VideoInit driver_name is NULL, change to NULL\n");
}
driver_name = NULL;
#endif

see https://github.com/weimingtom/onscripter-libretro_fork/blob/84464c45672085387df8269c648fdaa4ad160a5c/onsyuri_libretro/deps/SDL/src/audio/SDL_audio.c  
    /* Select the proper audio driver */
    if (driver_name == NULL) {
        driver_name = SDL_GetHint(SDL_HINT_AUDIODRIVER);
    }
#if BUILD_ALL_LOG
if (driver_name) {
	SDL_SetError("<<<<<<BUILD_ALL_LOG SDL_AudioInit driver_name is %s, change to NULL\n", driver_name);
} else {
	SDL_SetError("<<<<<<BUILD_ALL_LOG SDL_AudioInit driver_name is NULL, change to NULL\n");
}
driver_name = NULL;
#endif
```

## Install *_libretro.so and .info in Android  
* The so files couldn't be loaded in tf card storage.
* Set the info folder to tf card; install *_libretro.so into /data; Save the configuration.  
* Don't Set the info and the so folder all to tf card, *_libretro.so can not be executed outside /data/ folder,
You have to install core file, not copy or modify cores' folder      
```
我测试安卓版两个版本安装onscripter 和onsyuri libretro也是正常的。
不过要注意，如果是非官方的核心info文件，只能info指定文件夹，
然后安装核心so文件（需要保存配置）——如果info和cores文件夹都指定，
则无法运行核心so文件，可能因为tf卡不允许执行so文件，
所以只能通过安装核心来复制文件到有权限的地方，
然后info指向新目录（因为不能安装info文件）
```

## Other release versions of onscripter_libretro.so except me    
* Known three versions: rg28xx, crossmixos, and tieba (not include me)    
```
我目前知道有三个onscripter_libretro正式发布版本（不计算我自己在内，
我自己编译那个有严重bug），
第一个是rg28xx和同系列，出厂就有，应该是最古老的版本，字体有问题；
第二个是crossmix os版，工具链非官方，似乎是debian的gcc。
第三个版本应该是在tieba上发布的（难道是原作者？），
用的是trimui官方工具链（我也是用这个工具链），
我这三个版本都放到gh上，顺便比较测试

我试了，tieba版的onsyuri（非RA插件）是目前用于trimui的最完美的版本，
不过我不编译这个版本，除非是RA插件，我倾向于用最上游版本，onsyuri的代码是偏旧的
（为了整合jh版的代码），虽然和最上游代码差不多，不过最上游代码的ONScripter_text.cpp
还是有比较大的修改，当然我也还没研究清楚如何整合jh版代码到最上游版本

Trimui Brick的ONS模拟器.zip
```
* RG28xx_Upgrade_20240511-MOD-v2.0.7z\Roms\APPS\upgrade\update1.dep\update1\vendor\deep\retro\cores\onscripter_libretro.so  
* https://github.com/cizia64/CrossMix-OS/blob/main/RetroArch/.retroarch/cores/onscripter_libretro.so  
* (released with standalone non-system retroarch elf application) https://tieba.baidu.com/p/9114508080  
see https://www.bilibili.com/video/BV1stUsYrEy6/  
see https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/trimui_bilibili_not_by_me  
unzip ONS.7z to SDCARD:/Emus/  
* (onsyuri, without retroarch, standalone application) https://tieba.baidu.com/p/9161272364  
see https://www.bilibili.com/video/BV1stUsYrEy6/   
see https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/trimui_bilibili_not_by_me  
unzip ONSYURI.7z to SDCARD:/Emus/  

## Bugs or TODO  
* (TODO) VisionFive2 (Debian 11 ?) and BPI-F3 (Armbian, apt like ubuntu)
```
# How to buiild RetroArch-1.19.1 GLES2 version for VisionFive2, don't miss --disable-opengl  
./configure --disable-opengl --enable-opengles --enable-opengles3_2 --prefix=/home/user/ra/

# Build onsyuri_libretro, for visionfive2
make -j4
sudo mkdir /usr/lib/riscv64-linux-gnu/libretro
sudo cp *.info /usr/share/libretro/info/.
sudo cp *.so /usr/lib/riscv64-linux-gnu/libretro/.

# for bpi-f3, not sure
(???) sudo cp *.info /home/wmt/.retroarch/cores/.
(???) sudo cp *.so /home/wmt/.retroarch/cores/.
```
* (done) (TODO) macOS version dylib linking is failed
* tsukihime_en.zip, english 0.txt, If onscripter_libretro.dll load this game, the core will crash. If onsyuri_libretro.dll load this game, some strange characters like '|' will show
* Use depends.exe check the dll, too many export function names except retro_*, need to remove them.     
* (20250907) Known problems: If the game file path contains Chinese, the RetroArch core will crash. Make the path all full English.
* https://github.com/libretro/libretro-super/issues/1642
* https://github.com/libretro/libretro-super/pull/1710
* (done) How to cross compile it with mingw toolchain in xubuntu  
```
我测试过用ubuntu 20自带的mingw交叉工具链编译onsyuri_libretro的dll也是可行的。
测试过运行也是能用的，运行效果一样

我想了一下，还是不能用ubuntu自带的mingw工具链去编译onsyuri_libretro的dll，
虽然我测试过是没问题的，因为用交叉版的mingw编译会引入C库dll，
例如libgcc_s_seh-1.dll和libstdc++-6.dll和libwinpthread-1.dll；
如果用tdm版mingw编译则不会动态链接到这3个dll上 ​​​
```
* onsyuri核心会干扰部分掌机的F1上下文菜单，导致MENU键失灵（例如TRIMUI SMART PRO，可以用开机键代替），有时也会导致RetroArch上下文菜单的资源图片失效，字体失效导致中文变成问号    
* (Done) onscripter-jh_ori编译的核心产生闪退  
**TODO: 最好能加一下调试输出信息提示ons.getWidth()==0和可能包含了错误的头文件**  
**(Done) TODO: 编译RetroArch需要预先安装什么软件包(答:libsdl2-dev libx11-xcb-dev)**  
```
原因：libretro.cpp包含了错误的ONScripter.h头文件，导致ons.getWidth()返回0，
产生crash，如果指向正确的头文件目录即可解决这个问题

解决了上一年（没错，这个问题我想了一年）onscripter_libretro编译
jh原版代码的RA核心文件会crash的问题——其实主要不是代码的问题，
而是因为我包含错了头文件（包含到SJIS版的ONScripter.h头文件了）——
只要改成包含jh版的ONScripter.h头文件就不会闪退了，我晕。
这个bug的另一个原因是不能传递窗口大小为0给RA，
原来的代码没有做0大小窗口的判断，
我顺便加上了窗口大小为0时的异常处理（给它一个非0缺省的窗口大小）



core核心(_libretro.so)闪退的PC版调试方法  
（通过PC版xubuntu 20.04 64位的gdb调试）：  
（1）去下载RetroArch 1.19.1的源代码：
https://github.com/libretro/RetroArch/releases/tag/v1.19.1
（2）编译安装（可以不必编译成-g debug版，但.so动态库必须确保-g debug版）：
sudo apt install libsdl2-dev libx11-xcb-dev  
cd RetroArch-1.19.1  
./configure --prefix=/home/wmt/ra  
make -j8 && make install  
（3）gdb运行（不用理会界面的图片缺失问题，因为不影响调试）：
cd /home/wmt/ra/bin; gdb ./retroarch  
（4）如果崩溃的话会自动加载.so的调试信息
（5）编译安装-g debug版的so核心文件并且安装到
/home/wmt/.config/retroarch/cores/.下，
例如这样（只是举例，只要能编译成-g3 -O0即可）：  
make MIYOO=0 JH=1 V=1 DEBUG=1 clean &&
make MIYOO=0 JH=1 V=1 DEBUG=1 -j8 &&
make install2
see https://github.com/weimingtom/onscripter-libretro_fork/blob/master/onscripter-libretro/Makefile  
```
* libpng的ARM汇编代码（可能协程库也有）如何消除？    
* F1菜单退出动作有问题？会退出整个ra；还有有人反映问题如下
```
onsyuri_libretro的SDL退出逻辑有点bug，没有正确注销SDL导致该进程退出后，系统无法再次申请SDL
```
* (done, ignore) RGB10X运行我编译的核心时会失败中途退出（但能进入游戏开头，我用的是我的mizuiro测试游戏）
```
对于RGB10X，如果从：Launcher -> RETROARCH-RETROARCH or RETROARCH32，则会出现这种闪退情况；
如果直接通过：Launcher -> Options -> File Manager -> /opt/retroarch/bin/retroarch or retroarch32，也会出现此问题；
如果通过: Launcher -> ONScripter，进入则不会出现闪退；
故暂时忽略此问题，不修复此BUG

上次说的关于RGB10X无法运行onsyuri-libretro和onscripter-libretro的问题，
这个问题应该暂时无法解决，但不影响使用，
因为如果是从启动器直接启动/roms/onscripter目录中的游戏，
不会出现闪退。如果是从RA/RA32菜单进入或者从/opt下的elf文件启动进入，
才会出现闪退情况——我怀疑是动态库问题，不过没找到相关的错误信息，目前无法修复
```  
* (TODO) see onscripter_jp_test.zip, sjis版有一点乱字问题，其他应该都正常，sjis版(原版日文)的乱字是在点右键菜单选择回到开始的时候，显示确认是否，那里字乱了，不过在gbk版和yuri版都没有这个问题  
* (TODO) win32 onsyuri_libretro.dll, if change window scale to 1x, the black mouse cursor will be hidden  
* (TODO) Fail to compile it (SDL1 version) with old gcc,  
like RG300X gcw0 opendingux MIPS gcc toolchain   
(because of libretro-common compiling ?)    
* (done) 安卓版可运行，但需要很长时间整理ANDROID宏替换问题  
onscripter-libretro_fork_20241112_v2_perfect_run.7z  
* (done) 我试了一下编译运行trimui smart pro的onsyuri核心，虽然也可以运行，但声音不行  
* (done) No ARMv8 64bit support (cannot run on Trimui Smart Pro)  
* (done, see 0x0a problem) ONScripter save menu text is not shown with good charset (JH version ? original vesion ?)  
* (done, see 0x0a problem) JH version dialog text third line is outside the dialog
* (TODO) test ONS游戏整合包.rar, ONS.zip.001 (harddisk work_ons2, use Ons_for_PC.rar)
* (TODO) test PSP game like:  
```
[PSP][PC移植版][月姬][中文版].rar      
```
* (TODO) 解决tinycoroutine不支持aarch64问题（已从Makefile-jh.common注释掉）    

## （注：请买正版游戏, please buy steam games）可能有用的测试整合包，还有一些游戏不是整合的，还有一些是从别的网站拖下来
* ONS.zip.001, miyoo mini的 ons模拟器运行游戏测试, MIYOOMINI ONS游戏懒人包, RG35XXH-ONS模拟器，字体拥挤解决办法  
RG35XXP + H/游戏包补充/ONS  
ONS游戏整合包.rar    
* ONS游戏整合包, ONS.rar, ONS游戏整合包/galgame/开源掌机/新版RG35XX （有18慎）    
* 115上一些早期下载的Android ONS整合包，合集，和ONS英文游戏  
Open Source Nscripter (ONScripter) for Nintendo Switch + 31 Novel [NSP]  
云下载/ONS, ONS_Chinese, Gamex180,  [iOS]ONSCripte.ipa     
云下载/ONS_GalGame for Android, Galgamex7 for android [CHS]        
云下载/ONS Gal for Android, ONS版 已汉化Galgamex30 for android   
云下载/ONS_汉化硬盘版, Gamex21    
云下载/ONS_CC, Gamex3  
ons_111, Gamex2  
gift_for_ONS  
ONS-gal  
ONScripter for PSP  
NS工具下载   
Ｇ線上の魔王_For_ONS  
（通常不是ONS）国产Gal, 黙示    
* baidupan上一些早期下载的ONS整合包，还有一些PSP移植游戏（解压后就能看到其实是ONS来着）,还有一些买的合集     
narcissu for psp β.zip  
20160605/视觉小说/NOeSIS外伝〜色亡き世界〜, Ironaki_1_1.zip  
20160605/视觉小说/Tsukihime -English-.7z  
20160605/视觉小说/孤独少女的百合物语  
ONS游戏.doc  
游戏本体   
scenario(只是一些早期取出文件)  
全中文300部，PSP移植游戏，[PSP][PC移植版], [中文版]    
* See yinxiangbiji, galgame购买, _ons_all_1, _ons_all_2, _ons_1, _ons2, 我的资源  
某个可能已经挂掉的tieba（参考wmt_vn_study的issue）  
* Steam, 有些是ponscripter的(utf-8), NOeSIS三作还有水仙1+2, 海猫(Umineko), 等等等等    
* 月姬简体中文测试beta  
tsukihime.rar  
* for android.rar  
* 月は東に日は西に  
* Princess Holiday 公主假日  
* Binary Pot
* の资源（ons端），有部分文件失效拿不到
* 公主恋人ons汉化版
* ONS_tianshi, 永不落幕的前奏诗.7z
* 行动派ons, 合集300多个
* from linuxgame.cn, AIR.Appimage, 我所希冀的未来.tar.xz  
* lyricallisp_free-1.7.zip, http://lyrical.bugyo.tk/, 日文版, 魔法言語 リリカル☆Lisp Free      
https://github.com/zick/Magical-Language-Lyrical-Lisp/  
https://www.zhihu.com/question/37994622/answer/79839802  
* A Dream of Summer.7z, 盛夏之梦 A Dream of Summer 中文版    
* 115, 竜神ナーガ2_体験版_QVGA.rar, 中文版, need use other exe      
* 115, [sakura]勇者大战魔物娘3章整合1.02版.7z, no exe, encrypted ?  
* 115, 一生一次的机会, sanarara, (unencrypted) sanarara_chs_v1.0@星空网@幻の空@暗の世界.rar, (unencrypted) SANARARA@星空网@幻の空@暗の世界.ISO  
* 115, for psp, uminekoep1.zip  
* 115, (.ns2) Lilitales -リリテイルズ- ver1,00, 莉莉傳說, 莉莉传说  
* (TO BUY) steam game, Lilitales, 莉莉传说   
https://store.steampowered.com/app/1141100/_/  
* projects_20241018.7z
* (?) 万花镜手机端ons
* 迷你龙系统, 迷你龙ONS2, 合计6个游戏
* _ons_all_1, Downloads_index_20211026.rar, krkr游戏目录.xlsx, 约346行, ONS目录.xlsx, 约180行, _ons_all_2  
万人迷游戏2019整理资源表（请各位同学珍惜，不要到处传播，被封盘就没了）   
注: 太多了, 不知道是否可用, 只能当作目录来用   
```
这一本只不过是绝世武功的目录
——鹿鼎记
```

## games test  
* tsukihime_en.zip, english 0.txt, If onscripter_libretro.dll load this game, the core will crash. If onsyuri_libretro.dll load this game, some strange characters like '|' will show
```
Crashing may be caused by ENABLE_1BYTE_CHAR ???, not sure,
or maybe the upstream source no longer support English 0.txt    
```
* 魔女的花园：按Y快进后有时候会出现各种立绘错乱位置叠加（可能没消失，或者可能变得很巨大，难道是显示头像显示到主屏幕上？yuri版也有这个问题）；  
读取进度菜单最后-号错误折行（yuri版没折行）；  
yuri版快进到开头某段偶尔可能会闪退；  
开头有一段对话对话框左上角不显示说话人（例如“魔女”），但yuri版没这个bug；  
（20250320 fixed, see FIX_TACHI_IMAGE_PNG_MASK_BUG）一些图片被当作带遮罩立绘显示导致少了右半边一半；  
```
关于上次修复onscripter RA核心（注：我不是这个核心的原作者）对于立绘背景不透明的问题，
通过图片右半边的遮罩实现立绘透明背景效果，其实我测试过是有问题的——它会导致
其他的少数游戏的立绘出现别的问题（例如魔女的花园），
因为它会错误把一些立绘图片横向对半切走一半，
或者说它会把一些不带右半遮罩的立绘当作带右半遮罩来处理。
这个问题目前我还没找到方法解决

20250320:重新修复FIX_TACHI_IMAGE_PNG_MASK_BUG, see ONScripter_image.cpp ONScripter::loadImage isHaimao
昨天我尝试再次修复onscripter RA核心（我不是核心的作者）的遮罩立绘问题，
方法是在所有逻辑的最后加上一段判断右半边
（实际上程序是判断左半边，原因不明）图片是否都是黑白灰三种色，
如果不是的话当作非遮罩立绘处理，
如果是的话当作遮罩立绘处理，暂时似乎可以解决问题，
避免其他游戏的图片被错误当作带遮罩的立绘来显示
（实际是会被当作24色不带透明通道的图片处理导致显示错误）
```
* 遥仰凰华：  
主菜单上下切换菜单时显示文字错位（yuri版也一样）；
(20250307 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG) 读取进度菜单最后-号错误折行（yuri版没折行）；  
下方文本框左侧边缘有一条垂直向下的一段绿色线（有时候整个左侧不含黑边部分的左边缘都是绿色，yuri版也一样）；  
不确定是否有乱字情况  
* 苍蓝眼瞳的人偶：  
(20250307 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG) 读取进度菜单最后-号错误折行（yuri版没折行）；  
读档菜单似乎无法向下循环到顶，不过好像又没出现这个bug了，可能已经修复  
* 精爆双姬（这标题谁起的？）：  
(20250307 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG) 读档菜单最后-号错误折行（yuri版没折行），  
正文最开始那句话有个方块字（yuri版也是），不过后面似乎没太多乱字情况（不确定，待考）    
* 秽翼：
读档似乎有乱码
(20250307 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG) 和最后-号错误折行（yuri版没折行），  
字体可能太小了，  
屏幕下方黑边（顶部对齐）；  
yuri版类似，只是读档没折行，但读档标题似乎乱字？也可能没事    
* 海猫（包括ep1-4, ep5-8, 羽）：  
(20250307 fixed, see FIX_TACHI_IMAGE_PNG_MASK_BUG) jpg转透明图双列的立绘图全都没有正确显示成透明背景的立绘图（立绘不透明穿透），yuri版也有这个bug
修复立绘不透明背景bug后依然有问题，立绘有闪烁效果；  
【】对话括号并到同一行（缺少右引号）；  
有时候会错误折行      
```
海猫的ONS移植版的立绘不透明问题，我试过可以用某个版本的onscripter
或者最终版onscripter-en来运行看到立绘的透明背景效果，
如果用onsyuri或者其他onscripter版都无法解决（立绘背景不透明）。
我可以拿到正确版本对应的onscripter-en源码，
至于是否能解决，目前还不好说 ​​​

onscripter立绘遮罩的bug我已经找到方法修复了，方法是把onscripter-en
（非常旧的版本，在2009年左右）里面loadImage()后半部分的增加的代码搬过来即可（有两处）。
有时间我会把修改更新到onscripter-libretro_fork。
这个bug在上游最新版和onsyuri中也存在，
只有很少中文版本和所有onscripter-en修复了此bug

tachi_image_png_mask_bug.txt

关于上次修复onscripter RA核心（注：我不是这个核心的原作者）对于立绘背景不透明的问题，
通过图片右半边的遮罩实现立绘透明背景效果，其实我测试过是有问题的——它会导致
其他的少数游戏的立绘出现别的问题（例如魔女的花园），
因为它会错误把一些立绘图片横向对半切走一半，
或者说它会把一些不带右半遮罩的立绘当作带右半遮罩来处理。
这个问题目前我还没找到方法解决

20250320:重新修复FIX_TACHI_IMAGE_PNG_MASK_BUG
```
* 月姬：跳过开头序幕，进入主菜单，选第1和选第2项进入正文，开始就有大段乱字和正常夹杂；yuri版没有乱字
* 寒蝉：
按Y跳过开头OP，到正文开始等待输入的动画图标底色是紫色；  
(20250307 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG) 按X跳到读取菜单最后的-号被回车折行了；  
yuri版也是等待图标紫色背景，但读取菜单的-号正常（不错误折行）  
```
关于onscripter出现加载界面回车折行的bug，
我查到应该是我融合onscripter和onscripter-jh代码时造成的bug
（原版onscripter-jh不会出现这个bug），
我尝试通过修改num_xy数组（可能是用于存储每一行最多显示的字数）
来防止提前折行换行。可能另一个bug退出对话框的问号折行也是
因为这个bug导致的，待考，这个bug是否已经改好也待考，
因为改这个bug影响太大了，要等以后有时间再详细测试，
或者尝试把文本外框的矩形用红色线画出来。
这个bug修改我也会很快提交
（注：上述修改有bug，会导致所有文本的折行规则出问题）
debug_load_menu.txt  

我重新修复自己魔改版的onscripter RA核心的加载菜单文本折行bug
（其实包括保存菜单和确定退出菜单和确定菜单），我这次不改FontInfo.cpp了，
而是直接改ONScripter_rmenu.cpp，因为我发现可以修改num_xy[0]和setXY
来微调文本框的宽度和文本框的左位置，
如果只改这里可以避免改变所有文本框的折行规则
see ONScripter_rmenu.cpp, debug_load_menu.txt, FIX_LOAD_MENU_LINE_WRAP_BUG
（20250316重新修复）
```
* 天使的工作：按Y跳过开头的一大段OP动画，到正文开始就有大量的乱字和正常字夹杂，主菜单默认选第3项回想模式（yuri版默认不选），读取也是默认选第3项（yuri版默认不选）；yuri版没有这些问题，没有乱字情况  
* 初音之歌-铃音之声：选第2项【初音之声】，开头快进到下着照后面，确认存储卡，【未来】【明显是拍太多了吧!?】上一句【哦，现在，318...】乱字；yuri版也会乱字  
* Steam游戏官方中文版, noesis01, NOESIS01-诉说谎言的记忆之物语: ons和onsyuri版都闪退
```
onsyuri版运行noesis01闪退问题在升级freetype（2.13.0升级到2.13.2）后解决，见版本20250425左右修改（编译输出版本是20250426）      

我用自己编译的onscripter-libretro的RA核心打开noesis01和noesis02闪退，好像是因为加载字体那里出问题了，
导致font空指针——但很怪的是如果我编译单独程序（非RA），链接xubuntu自己的开发库(sudo apt安装）
则不会出现空指针和闪退（俩游戏的情况一样）。我暂时不改这个bug，
我估计可能需要整个替换deps下的freetype源代码才能修复这个问题，
或者找找有没有更好的方法

20250316, from
freetype-2.13.0
sdl_ttf-2.0.11
downgrade (migrate) to ->
freetype-2.3.5
sdl_ttf-2.0.8
```
* Steam游戏官方中文版, noesis02, NOESIS02-羽化, NOeSIS-羽化: ons和onsyuri版都闪退
```
see upper  
```
* (TODO) running failed: narcissu for psp β.zip
* 突然之间发现我已恋上你：（20250209修复）无法进入；yuri版正常，语音和bgm似乎有点破音，立绘似乎有点左右压扁。  
修改无法进入的bug后，游戏开始开头第二句有乱字情况；  
游戏是宽屏的导致4比3屏幕的字体太小（居中缩小有黑边），如果RA的输出设置为全屏填满不留黑边（上下拉长），字体会清晰一些；  
修改无法进入的bug后，加载、保存和历史记录有乱字情况；  
```
see ONScripter_command.cpp:2347 int ONScripter::gettagCommand() nullptr bug
don't know reason   
```
* 我所希冀的未来：（20250209修复）进到主界面，然后就开始不了；yuri版正常，终了对话框少了终字    
```
see ONScripter_command.cpp:2347 int ONScripter::gettagCommand() nullptr bug
```
* 孤独少女百合物语：（20250209修复）进到主界面，然后就开始不了；yuri版正常，主菜单无法选择结束游戏      
```
see ONScripter_command.cpp:2347 int ONScripter::gettagCommand() nullptr bug
```
* 水仙1+2：叠行导致有些字没显示，超出屏幕；yuri版没缺字，但有时也会超出屏幕右边    
* 纯白交响曲：新吾名字后面有个方块，bgm似乎有破音;yuri版没有方块  
* 待考：(20250307 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG) 退出问号有回车；yuri版没这个问题     
* 星之梦：对话偶尔会叠到同一行；start无法自动模式  
* eden：自动模式声音会截断  
* 秋之回忆2: yuri版，遇到选择肢时，按X会跳到新的右键上下文菜单（再按一次X退出上下文菜单，但选择肢不显示）  
```
我看到b站的演示，其实miyoo flip是有做ONS入口的，只不过出厂时候隐藏了（还隐藏了FFMPEG和FFPLAY）
只要把Emu/新建文件夹/ONS目录复制到Emu目录即可。我猜测可能觉得ONS（实际是onsyuri）核心有bug，
这个bug主要体现在进入RA后无法退出和调出RA菜单，只能通过ONS游戏本身的上下文菜单退出。
其实我也注意到RA使用onsyuri后会有乱字情况，不过我没找到方法解决
```
* 纯白交响曲：yuri版，如果按住Y快进不放手，可能到饭堂时候会闪退（可能是因为内存不足？），但如果不快进，按A前进，不闪退  
* 秋之回忆2: (20250322 fixed, see FIX_MEMORIES_OFF_2ND_SYS_BMP_BUG)所有版本，首页菜单-图片鉴赏-选上下进入，缩略图会花屏；似乎无法通过方向键切换到旁边的缩略图；
```
onscripter RA核心（我不是核心的作者）修改，
尝试修复秋之回忆2的画册缩略图的bug，勉强改成这样。
造成缩略图雪花屏的原因是把32色强行放到24色bmp中，
导致后面有一部分数据丢失了，
我把丢失的数据用白色填充，
所以修复bug后上半部分的图片是白色的，
我也没办法 ​​​

(TODO) 理论上可以设置黑色或者白色作为透明色，但暂时还没尝试修改，
所以修复后仍然会有白色或黑色背景色，这个问题可能还能继续改进
```
* 秋之回忆2: （20250316 fixed, see FIX_LOAD_MENU_LINE_WRAP_BUG）按X-上下文菜单-退出-【是否】变成右对齐【否是】（yuri版无此bug）      

## References  
* (origin, dead?) https://github.com/iyzsong/onscripter-libretro
* https://github.com/gouchi/onscripter-libretro  
* https://github.com/madcock/libretro-onscripter    
* (origin) https://github.com/YuriSizuku/OnscripterYuri/tree/master/src/onsyuri_libretro  

## ARM Toolchain (all use one toolchain, include a30 and mini and rg28xx and rpizero2w, not include Trimui Smart Pro aarch64)  
* [MAIN, First used, target 64bit] (for Trimui Smart Pro and Trimui Brick, aarch64) https://github.com/trimui/toolchain_sdk_smartpro/releases/tag/20231018
* [MAIN, Second used, target 32bit] (for miyoo a30) https://github.com/XK9274/a30-sdk-miyoo/releases/tag/16042024  
see https://github.com/weimingtom/miyoo_a30_playground  
see https://github.com/weimingtom/onscripter-jh-miyoo-a30  
* (not tested) https://releases.linaro.org/components/toolchain/binaries/latest-7/arm-linux-gnueabihf/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf.tar.xz  
see https://releases.linaro.org/components/toolchain/binaries/latest-7/arm-linux-gnueabihf/  
* (for miyoo mini, not tested) https://github.com/Yorisoft/HelloMiyoo  
see https://github.com/shauninman/miyoomini-toolchain-buildroot/releases/tag/v0.0.3  
see https://github.com/shauninman/miyoomini-toolchain-buildroot/releases/download/v0.0.3/miyoomini-toolchain.tar.xz
* (for rpi0, not tested) https://github.com/raspberrypi/tools/blob/master/arm-bcm2708/arm-linux-gnueabihf  
or use gcc on rpi3 / rpi4    
* (rg351p-toolchain, not tested) aarch64-buildroot-linux-gnu_sdk-buildroot.tar.gz    
see https://github.com/AdrienLombard/sm64-351elec-port/releases/tag/v1.0.0    
```
xubuntu 20.04 64bit  

sdk_miyoo282_allwinnerA33.tgz (inside gcc-linaro-7.5.0-arm-linux-gnueabihf.tgz tar xzf and move outside)  
staging_dir.tgz (only for weimingtom/onscripter-jh-miyoo-a30)
aarch64-linux-gnu-7.5.0-linaro.tgz
SDK_usr_tg5040_a133p.tgz (only for weimingtom/onscripter-jh-trimui-smart-pro)
android-ndk-r10e-windows-x86_64.exe
TDM-GCC-64_tdm64-gcc-10.3.0-2.7z (merge into msys)    
msys_v11_retroarch_build_64.7z  
msys_v11_retroarch_build_32.7z  

https://github.com/weimingtom/onscripter-libretro_fork/releases/download/v20250701/msys_v11_retroarch_build_32_20261221.7z    
https://github.com/weimingtom/onscripter-libretro_fork/releases/download/v20250701/msys_v11_retroarch_build_64_20261221.7z  

onscripter_cn_test.zip
onscripter_jp_test.zip
```

## Building ONScripter version and ONScripter-jh merge version for ARM
* Status: Miyoo A30 (tested)  
* Status: Miyoo Mini Plus (tested)  
* Status: RG28XX (tested)  
* Status: Xubuntu 20.04 x86-64 (tested)   
* Status: Waveshare GPM280Z2 (tested)  
* Status: Trimui Smart Pro and Trimui Brick (tested, 64bit aarch64)  
* Status: R36S (tested, 64bit aarch64)  
* Status: RGB10X (tested, 64bit aarch64)  
* For ONScripter version: make MIYOO=1 JH=0  
* For ONScripter and ONScripter-jh merge version: make MIYOO=1 JH=1  
* For PC xubuntu 20.04 x86-64 ONScripter-jh merge version: make MIYOO=0 JH=1  
* Also, you can convert 0.txt to UTF-8-BOM charset to use ONScripter version, not JH merge version, because newest version ONScripter may (?) support UTF-8-BOM     
* JH merge version is for GBK/GB2312 charset 0.txt   

## Xubuntu 20.04 64bit Ref  
```
sudo snap install retroarch
(Don't need to install snap,
don't use sudo apt install because that's too old version retroarch)  
see https://www.retroarch.com/index.php?page=linux-instructions  

retroarch->~/snap/retroarch/2879/.config/retroarch
或查看系统菜单games里面retroarch的快捷方式，打开后看设置，目录中的设置
```

## Test RetroArch version  
* xubuntu 20.04 64bit : RetroArch 1.19.1 (open RetroArch with desktop main system menu, not command line)  
$ make MIYOO=0 clean && make MIYOO=0  
```
/snap/retroarch/2879/usr/local/bin/retroarch  
/home/wmt/snap/retroarch/2879/.config/retroarch/cores  
https://docs.libretro.com/development/retroarch/compilation/linux-and-bsd/  
https://www.retroarch.com/index.php?page=linux-instructions  
sudo snap install retroarch  
```

* MIYOO A30: RetroArch 1.16.0 (for RetroArch32 from 软件应用 / APP)    
$ make clean && make  
```
/mnt/SDCARD/RetroArch/.retroarch/cores/  
(not used) /mnt/SDCARD/RetroArch/.retroarch/core_info/
Need to put all two files (.info and .so) to cores/  
Open 0.txt as content using RetroArch32
```

* MIYOO MINI Plus: RetroArch 1.10.2  
The first method: (not only) for .sh script running with ra32 with -L parameter.  
The second method: but you can also toggle "Show 'Load Content'" to load 0.txt.  
$ make clean && make  
```
/mnt/SDCARD/RetroArch/.retroarch/cores/
It can use same onscripter_libretro.so as MIYOO A30
launch2.sh (copy folder /mnt/SDCARD/Emu/FC)  
...
HOME=$RA_DIR/ $RA_DIR/ra32.ss -v -L $RA_DIR/.retroarch/cores/$EMU "/mnt/SDCARD/Roms/ONS/tukihime/0.txt"
Then run this launch2.sh with file explorer in MIYOO MINI Plus

Or
Toggle on Menu: 设置(Settings)-界面(User Interface)-菜单项可见性(Menu Item Visibility)-
显示加载核心(Show 'Load Core') and 显示加载游戏(Show 'Load Content') and 显示系统信息(Show 'Information')  
Then run 0.txt from menu 加载游戏(load content) and select core : ONScripter  
```

* RG28XX: RetroArch 1.18.0, 32bit  
$ make clean && make  
```
copy to /mnt/vendor/deep/retro/cores
```

* Trimui Smart Pro: RetroArch 1.18.0, 64bit (Trimui Brick is RetroArch 1.19.1 64bit)    
$ make MIYOO=2 clean && make MIYOO=2  
```
through sdcard reader, copy to SDCARD:\RetroArch\.retroarch\cores  
aka: /mnt/SDCARD/RetroArch/.retroarch/cores/onscripter_libretro.so  
```

* R36S: RetroArch 1.18.0, 64bit  
$ make MIYOO=2 clean && make MIYOO=2  
```
through retropie->file manager (from /roms/), copy to /home/ark/.config/retroarch/cores/onscripter_libretro.so  
Select+X or two joystick press down: retroarch quick menu
Select+Start: retroarch exit  
```

* RGB10X: RetroArch 1.19.1, 64bit  
ArkOS same as R36S  
$ make MIYOO=2 clean && make MIYOO=2  
```
through retropie->file manager (from /roms/), copy to /home/ark/.config/retroarch/cores/onscripter_libretro.so  
-+X: retroarch quick menu  
-+Start: retroarch exit  
```

* Android armeabi-v7a (Retro Arch 32-bit): RetroArch 1.19.1  
RetroArch_ra32.apk  
> cd jni  
> set PATH=%PATH%;D:\android-ndk-r10e  
> ndk-build  
(Modify Android.mk, include $(CORE_DIR)/Makefile-jh.common, to build jh version)   

* Android arm64-v8a (Retro Arch AArch64): RetroArch 1.19.1  
RetroArch_aarch64.apk  
> cd jni  
> set PATH=%PATH%;D:\android-ndk-r10e  
> ndk-build  
(Modify Android.mk, include $(CORE_DIR)/Makefile-jh.common, to build jh version)   
(Modify Application.mk, APP_ABI := arm64-v8a)  

* Windows 64bit, 1.19.1, win11    
RetroArch-Win64-setup.exe  
TDM-GCC-64_tdm64-gcc-10.3.0-2.7z  
msys_v11_retroarch_build_64.7z  
https://github.com/weimingtom/onscripter-libretro_fork/releases/download/v20250701/msys_v11_retroarch_build_64_20261221.7z   
gcc  10.3.0 (tdm64-1), msys  
$ make MIYOO=0 clean && make MIYOO=0  
modify Makefile with -m64  
NOTE: don't put two files with same prefix file name in cores folder (like onscripter_libretro.dllxxxx),    
keep only one dll file in cores  

* Windows 32bit, 1.19.1, win10      
RetroArch.7z, RetroArch-Win32, gcc version 5.1.0 (tdm-1), msys  
msys_v11_retroarch_build_32.7z  
https://github.com/weimingtom/onscripter-libretro_fork/releases/download/v20250701/msys_v11_retroarch_build_32_20261221.7z    
$ make MIYOO=0 clean && make MIYOO=0  
modify Makefile with -m32  
NOTE: don't put two files with same prefix file name in cores folder (like onscripter_libretro.dllxxxx),    
keep only one dll file in cores  

* Waveshare GPM280Z2 32bit, RetroArch 1.10.0, Retropie  
$ make clean && make  
Use WinSCP to copy to /home/pi/.config/retroarch/cores  
SSH user/pass: pi/raspberry  
or GPICASE2W, see retropie-buster-4.8-rpi2_3_zero2w.img.gz  
see GPICASE2W-display-patch-main.zip

## About loading core so file failed  
* Make sure .info and .so files are all put into cores/ folder  
* Try to delete cores/core_info.cache and restart retroarch  
**NOTE**: sometimes delete info/core_info.cache and restart.
* Another method is to change 'Settings->Core->Cache Core Info Files' to 'OFF',  
and then click 'Main Menu->Configuration File->Save Current Configuration' to save it and then restart it.     
```
我怀疑RA为什么有时候能加载核心文件有时候却不能，可能是RA本身的缓存问题，
我之前的解决方法是用--static-libgcc --static-libstdc++ -s来链接so文件，
不过也有可能不是这个原因。
我试过可以删除cores目录下的core_info.cache文件再重新启动ra，
就可以正常加载核心文件了，待考，反正就是很玄乎
（最好确保同时放入info和so文件）
```
```
windows版（32位，用mingw编译，我这个是在win11测试运行）的onsyuri_libretro.dll也可以编译出来了和正常运行，
晚上我可能先把修改过的代码提交到gh，然后等测试好再把所有平台的so和dll插件都重新编译一次。
可能需要刷新核心信息缓存，我的做法是设置-核心-缓存核心信息文件：设置为关闭，
然后菜单-配置文件-保存当前配置
```

## Build Android so file  
* Modify jni/Application.mk to change APP_ABI to armeabi-v7a or arm64-v8a.    
* Don't make the folder too long path name, it will fail to be compiled.   
* Execute ndk-build to compile it.  
* Change the so file name in folder libs.
* Changing APP_ABI to 'all' or multiple values will causes ndk-build too many warnings, so I use one target in APP_ABI per time I build it.     

## Debugging onsyuri_libretro.so on Android  
* BUG: android couldn't load core (fixed)  
```
我大概定位到onsyuri_libretro（onscripter_libretro的SDL2版，
基于onscripter-yuri）在安卓版RA上显示出问题的地方，
应该是在ONScripter::initSDL()里头有一段SDL_GetDisplayMode(0, 0, &mode);的代码用于缩放屏幕，
我怀疑可能这个函数没返回正确的像素大小导致整个屏幕都显示不出内容，和SDL2代码无关。
我的做法是加上一个宏定义判断跳过这段代码
```

## Debugging onsyuri_libretro.so on Trimui and RG28XX    
* BUG: trimui smart pro and rg28xx couldn't load core (fixed), and trimui smart pro no sound (fixed)    
```
上次我编译的onsyuri_libretro，关于trimui smart pro和rg28xx无法加载这个核心，
我改了一下，似乎又能用了，虽然trimui无声音问题仍然未解决。
rg28xx我是删了核心重新安装就正常，不清楚是不是info文件没读对
（也可能是因为我重新编译过so的原因）。至于trimui之前无法加载核心so，
应该是因为我改了SDL2的pthread部分代码导致的，改回去就没问题了，
至于声音，可能是因为dsp设备有问题，但不确定具体位置。
这部分修改代码未提交，我只提交了测试so文件和一些patch说明
```
```
我查到为什么onsyuri_libretro在其他设备上都有声音，唯独在trimui smart pro上没有声音，
是因为SDL2音频驱动被外部环境变量SDL_HINT_AUDIODRIVER干扰了，
选择加载了dsp音频驱动，然而dsp音频驱动没有实际编译进去代码里，
当然就会没声音了，实际应该是NULL，加载dummy SDL2音频驱动。
修改方法就是强制跳过或者直接赋值NULL给SDL_AudioInit的driver_name参数即可
```

## About onsyuri_libretro/deps/SDL_config.h and SDL_dynapi.h  
* The *_libretro.so need to overlay SDL_config.h and SDL_dynapi.h in SDL2.
* SDL_config.h overlay is through Makefile CFLAGS (you can also delete all SDL_config.h files except deps/SDL_config.h)     
* SDL_dynapi.h overlay is failed, so I have to modify all SDL_dynapi.h everywhere  

## xbox360 wireless controller wrong input  
* Sometimes I have to disable xbox360 wireless controller device on Windows, otherwise the button input will be frequent  
 
## onscripter_libretro cursor0.bmp not shown and drawString output characters wrong when it meets 0x0a  
* Adding code to show or hide cursor in processText()     
* Try to eat 0x0a character to solve this problem  
```
我合并的onscripter_libretro jh版的两个显著bug，不显示等待输入光标和字符变乱的bug，
我似乎找到办法修复了，这两个问题都是我合并text.cpp代码时造成的，
等待光标的显示隐藏代码需要参考原版的写法。至于第二个问题乱字问题，这个比较难解决，
我是通过在textCommand和processText函数中消除0x0a字符（斜杠r回车）的方式，
看能不能解决这个问题，但不是很确定，可能最终还是要研究原版的写法来规避这个bug
（我测试过用原版不修改的话会显示不出字符，所以必须修改）
```
* Debugging VC6 project see also    
https://github.com/weimingtom/onscripter_mergejh_sdl1_fork    
* UTF8_CAPTION not necessary    
see https://github.com/weimingtom/onscripter_mergejh_sdl1_fork/blob/master/win32_prj/ref.txt    
* change all sources to sjis or gbk, see    
https://github.com/weimingtom/onscripter-libretro_fork/blob/master/onscripter-libretro/deps/onscripter-jh_gbk.txt  
https://github.com/weimingtom/onscripter-libretro_fork/blob/master/onscripter-libretro/deps/onscripter_sjis.txt  

## (TODO) 关于合并onscripter-libretro的三个历史版本还没做的事情    
* 一些还未完成的任务，如果有必要请回滚到v20250218继续研究
```
加入en代码
合并deps未完成
未测试sdlthread开关下的代码  
忽略了libsdl/sdl_image.cpp文件  
```

## 从ONS模拟器贴吧(ons模拟器吧)看来，ONS还有很多bug未修复  
```
如果从ONS的tieba和我自己实际去测试过，onscripter和onscripter-jh的源码bug数量应该是成吨的，
或者说这是个很棘手的问题（没人愿意改好这些问题），
对比起来，PPSSPP的bug都没ONS那么多，
我都怀疑做这些ONS汉化移植工作的人是用nscripter
测试运行的——不会告诉我是凭空做出来的吧，
或者说是故意这么搞的
```

## (TODO) Porting onscripter-plus
* https://github.com/weimingtom/onscripter-plus_fork
* Should first solve the problem about -funsigned-char

## (TODO) Porting ONScripter-Jh-rg351v without linux/uinput.h
* https://github.com/guangmingwan/ONScripter-Jh-rg351v
* https://github.com/weimingtom/onscripter-libretro_fork/tree/master/out_bin/rgb10max3_thridparty_jelos_not_by_me_20250525
```
我似乎找到jelos版onscripter的出处，可能是这个：guangmingwan/ONScripter-Jh-rg351v。
它的摇杆鼠标的原理是通过虚拟鼠标设备DFC Virtual Mouse来把摇杆转成鼠标
（通过linux/uinput.h），
不过这代码我觉得移植能力不佳，可能另外想办法重写，因为这些修改依靠uinput.h头文件，
但无法确保所有平台可以这样做，而实际上应该是可以做到跨平台摇杆转鼠标的
```

## (TODO) MINGW build toolchains (for building .dll files for Windows), need to be uploaded  
* (TODO) upload msys_v11_retroarch_build_64.7z and msys_v11_retroarch_build_32.7z    
https://github.com/weimingtom/onscripter-libretro_fork/releases/download/v20250701/msys_v11_retroarch_build_32_20261221.7z    
https://github.com/weimingtom/onscripter-libretro_fork/releases/download/v20250701/msys_v11_retroarch_build_64_20261221.7z   
* mingw32 and mingw64 build tool, I use a mod version of msys_v11 (mixing msys_v11 and TDM-GCC)  
https://code.google.com/archive/p/ossbuild/downloads?page=2  
https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/ossbuild/msys_v11.7z  
https://jmeubank.github.io/tdm-gcc/  
see https://github.com/weimingtom/jamvm_mingw  
see https://www.iteye.com/blog/weimingtom-726247   
see https://www.iteye.com/category/162578    

## Debug on Trimui Smart Pro
* Use gdb attach
```
> adb shell
$ ps aux | grep ra64
(Get first colume PID, like 2810)
$ gdb attach 2810
(gdb) set solib-search-path /mnt/SDCARD/RetroArch/.retroarch/cores
```
* ulimit -c unlimited, see https://github.com/weimingtom/ppsspp-1.18.1_fork
```
If you use ulimit -c unlimited, the core dump file may be saved to /tmp folder
cat /proc/sys/kernel/core_pattern
 _____  _              __     _
|_   _||_| ___  _ _   |  |   |_| ___  _ _  _ _
  | |   _ |   ||   |  |  |__ | ||   || | ||_'_|
  | |  | || | || _ |  |_____||_||_|_||___||_,_|
  |_|  |_||_|_||_|_|  Tina is Based on OpenWrt!
 ----------------------------------------------
 Tina Linux (Neptune, 5C1C9C53)
 ----------------------------------------------
root@TinaLinux:/# cat /proc/sys/kernel/core_pattern
cat /proc/sys/kernel/core_pattern
/tmp/%e.%t.%p.%s.core

But core dump file may be too big (about 300 MB)
```

## Why onscripter_libretro.so and onsyuri_libretro.so crash in Trimui Smart Pro S ? (This issue has been resolved in the version trimui_smartpro_S_tg5050_sd_base_20251222.7z)    
* Problem: Launching from Apps/BootRetroArch and loading onsyuri_libretro.so core file (or any other core file)  will crash  
* Solve: Put onsyuri_libretro.so (renamed to onscripter_libretro.so)  to Emus/ONS (see  
https://github.com/weimingtom/onscripter-libretro_fork/blob/master/out_bin/trimui_bilibili_not_by_me/ONS.7z   
) to run RetroArch cores, I don't know why.  
```
trimui smart pro s研究。ra核心闪退的问题初步解决了。
我绞尽脑汁用尽一切方法都查不出为什么我编译的onsyuri核心在这台掌机上会闪退，
然后我发现其他核心也会闪退，只不过如果通过sh文件命令行参数形式加载核心，
放在Emus子目录下执行（通过trimui系统启动），则不会闪退
（不能通过Apps中的全能模拟器来加载cores核心文件）
——至于为什么会这样和怎么解决，暂时还不知道
```
* This problem is solved in trimui_smartpro_S_tg5050_sd_base_20251222.7z  
https://github.com/trimui/assets_smartpro_s/releases/tag/20251222  

## (TODO) The newest implementation of onscripter_libretro.so, not included in this repo   
* wuffs_aux::sync_io::FileInput    
https://github.com/madcock/libretro-onscripter/blob/main/sdl-libretro/SDL_image.cpp  
Using strings.exe -n 8 onscripter_libretro.so, see https://github.com/christianhaitian/retroarch-cores/blob/master/aarch64/onscripter_libretro.so.zip    
out_bin/arkos_aarch64_not_by_me/onscripter_libretro_20251208.so  

## The newest implementation of onsyuri_libretro.so  
* ONS_LUA_HANDLER_PTR, onsyuri_mouse_joybtn  
Using strings.exe -n 8 onsyuri_libretro.so, see https://github.com/christianhaitian/retroarch-cores/blob/master/aarch64/onsyuri_libretro.so.zip    
out_bin/arkos_aarch64_not_by_me/onsyuri_libretro_20251207.so  

## (TODO) Use w64devkit
* https://github.com/skeeto/w64devkit
* https://www.52pojie.cn/thread-1962073-1-1.html
* https://github.com/wojiaodbqni5213/Moonreel/blob/main/core/Makefile
