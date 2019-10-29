# StratumOS 💻
### 📱 remote controlled Linux system
---

StratumOS is an operating system managed thru internet website panel and smartphone App, based on standard Linux Distribution. One of the main goal is that, the StratumOS could be fully automated and independent system but integrated with global network at the same time. It is secure and has fully implemented modern encryption mechanisms.
The modular StratumOS can be supplemented by adding plugins written in various programming languages, e.g. C, C ++, Python, Perl, Go and others used on Linux platform.
Plugins can be written by both beginners and advanced developers.

[Stratum OS]: http://stratumos.com
[StratumOS]: http://stratumos.com
[website]: http://stratumos.com
[syntax]: http://stratumos.com
[personal assistant]: http://stratumos.com

### ⭐️ StratumOS is:
* a special purpose Linux machine (eg. to do some automatic tasks) runs 24/7,
* safe, ie. all sensitive data are encrypted and stored locally,
* safe, behind firewall with default SSL and SSH authentication enabled for internet connection,
* open source with General GNU license,
* controlled via Internet webpage, smartphone and tablet app,
* accessed behind firewall without open ports,
* Plug&Play, designed to be easy to use and get started (ie. runs without complicated setup and installation for standard user),
* deeply configured for developers,
* under development Beta version,

### ⭐️ StratumOS can run:
* as Virtual Machine appliance (VMware, VirtualBox, Docker Container etc.),
* as machine on dedicated hardware platform (PC i386, ARM, RaspberryPi, headless hardware eg. router)
*

### ⭐️ StratumOS has:
* own REST API - Representational State Transfer - Application Programming Interface
* virtual or real desktop,
* local CLI - Command Line Interface available locally,
* remote DOP - Developer's Online Platform available on [website]
* easy devop's [syntax],


### ⭐️ Main goals
* clean and simple implementation in main Linux distributions eg. Ubuntu, Debian, CentOS, Rasbian
* minimalistic simple code,
* save storage and operating memory usage,
* independent,
* full support for automatic processes
* full support for high standard encrypted internet connection,

┌―――┐   ┌――┐         ┌―――――┐  
│ User  │---│  UI   │----│ StratumOS │  
└⁯―――┘   └――┘⁯ ⁯ ⁯ ⁯ ⁯ └―――――┘  

### ⭐️ Installation  
* Download from [website]
* Run locally and connect remotely,
* For more detailed information see the wiki,

### Deploy the StratumOS
There are a few options for deploying the Stratum OS in your project
1. As Virtual machine at VirtualBox, VMware, Docker or Kubernetes
2. As dedicated microcomputer runs with Linux.
3. As additional instance at existed device with Linux embedded.  

### ⭐️ Setup
* Login on website or App,
* For more detailed information see the wiki,
*  

### ⭐️ Genesis

Let's suppose you have some regular online tasks to do. For example, checking commercial process, running regular personal process, checking if any specific event has occurred and react with specific action, etc.
In that case you have to login to your device and spend some time to do that tasks. Every day, week, month and so on, and if you have a lot tasks to do , that will take a lot of your time.  
[StratumOS] will help to automate boring stuff and you will spend time for more attractive things from life.
Yes, it is some kind of robot, but in this case, more advanced, more personal and safe to use.
The benefits are unbelievable.
You have time to go on green grass and machine will do everything for you.  
Be free and use your life!  

The machine with Stratum OS installed can be named as "[personal assistant]".
That machine can be technically every electronic device with any operating system installed. At this time only Linux system is supported.

---
[Basic Syntax]: /basic-syntax.md
### ⭐️ Developers guide
- linux bash CLI
  - [Basic Syntax]
  - Advanced Syntax
  -
- API


Test with some lines...
Space  
 ┌─│┐└┘  
Space U+2000 En Quad  
 ┌─│┐└┘  
Space U+2006 Six-Per-Em Quad  
 ┌─│┐└┘  
Horizontal Bar  

| Linux Distribution | Platform | Desktop | CLI | API | DOP |
|---|---|:---:|:---:|:---:|:---:|
| Debian | VM, i686, x64, RISC | ✔️ | ✔️ | ✔️ | ✔️ |
| Ubuntu | VM, i686, x64 | ☑️  | ☑️ | ☑️  | ✔️ |
| Fedora | VM, i686, x64 | ☑️  | ☑️  | ☑️ | ✔️ |
| Raspbian | ARM | ✔️ | ✔️ | ❌ | ✔️ |
| Enigma 2 | ARM, MIPS, Cortex | ☑️  | ☑️  | ❌ | ✔️ |
| DD-WRT | ARM, MIPS | ☑️  | ☑️  | ❌| ✔️ |

✔️ - ready, ☑️ - under development, ❌ - not available  

## ⭐️ Syntax

#### Simple syntax

``` sh
stratum place:action [--paremeter] ['file']
```

``` shell
#or
st place -p # runs on default place, ie. tty1
#or
st action -p
#e.g.
stratum cron:on --time:1240 'script.sh' # switch cron task at 12:40 every day
stratum cron:off '/home/user/path/script.sh'
stratum cron:off # switch off all cron's tasks
stratum shell --mem:free # return free memory
stratum db:create 'database_01.table1' # create 'database_01' with 'table1' in default database engine
st db:delete 'database_01.table1'
st db:insert 'database_01.table1' --data:

stratum aliases: "st" "str" "sos"
st ...
str ...
sos ...
```

default parameters in *stratum.json* file

``` json
{
 display=":0"
 db_engine="sqlite3"
 web_browser="chrome"
 terminal="xterm"
 shell="bash"
 python="2"
}
```

or *stratum.conf* file

```
 display=":0"
 db_engine="sqlite3"
 web_browser="chrome"
 terminal="xterm"
 shell="bash"
 python="2"
```
#### Advanced syntax

``` sh
stratum place:action [--paremeter] method d:0 [--paremeters]
# d:0 - display 0
#
```
``` sh
st action:place -p d:0
```

---

# 📚 Copyrights
System 66 International
