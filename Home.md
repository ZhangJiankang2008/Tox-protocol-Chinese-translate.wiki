# **Tox 协议翻译**
# 介绍

本文件是TOX协议规范文档以及实现该协议所需的所有支持模块。本文件的目标是提供必要的指导，保证完整正确地实现该协议。
## 主旨
本节概述了Tox的目标及非目标,但容易混谈为目标的条目。本节内容有：
* TOX协议所期望解决的问题的基本了解；
* 阐述了一种方法来验证协议所定义的内容是否确实解决了这些问题；
* 能够在自己重新实现该协议时做出更好的权衡和决策的能力。
## 目标
* **认证**：TOX旨在提供可认证通信。即在通信过程中，双方都可以确定对方的身份。通过用户公钥来区分用户。tox协议目前未包含initial key exchange。将来，tox可能提供一种使用challenge/response或shared secret based exchange进行初始身份验证的方法。<br>
当密钥泄露，用户的身份将被泄露，攻击者可以冒充该用户。密钥泄露时，用户必须用新的公钥创建新的用户标识。
* **端到端加密**:tox协议建立端到端加密通信链路。 *共享钥(shared key)是使用Diffie-Hellman-like方法生成出来的，因此密钥永远不会通过网络传输。(请看原文)*

* **转发加密**：当peer链接建立时Session keys会 re-negotiated。
* **隐私**：当tox建立了一个通信链路时，它的目标是避免泄露给任何第三者本链路当事人的身份（即他们的公钥）。<br>
此外，它旨在让第三方不能获得用户的IP地址。
* **Resilience 弹性**：
    * 架构独立性：Tox尽可能避免依赖服务器。通信不通过中央服务器传输或存储。连接入一个tox网络需要连接到一个名为bootstrap node的已知node。任何人都可以运行一个bootstrap node,用户并不需要对bootstrap node有一点点的信任。
    * TOX试图在复杂难度大的网络情况下建立通信链路。包括连接到NAT或防火墙后的peer。采用多种技术来实现，UDP hole-punching, UPnP, NAT-PMP, other untrusted nodes acting as relays, and DNS tunnels。
    * 基本Denial-of-service 攻击(Dos 攻击)防御：短暂的超时使网络具有动态性，抵御攻击。
* **最小配置**：tox的目标是用户接近零配置。相对于安全性也侧重用户友好性。TOX旨在让普通用户更容易实现更好的安全性。

非目标

* **匿名**不在tox协议本身的范围内，但tox提供了与提供匿名的软件（如Tor）集成的简单方法。<br>
默认情况下，tox试图在peers之间直接建立连接；因此，每个peer都知道对方的IP地址，同时第三者也能够探测到这些IP地址之间已经建立了连接。建立直接连接的一个原因是，在当前的网络基础设施中，通过匿名网络实时多媒体对话是不可行的。

Threat model<br>
TODO（iphydf）：Define one.

数据类型<br>
所有的数据类型在第一次使用前都被定义，并给出了它们的二进制协议表示。protocol representations是规范的，必须严格按照规定执行。对于某些类型，建议使用人类可读的representations。An implementation可以选择不提供这样的representation或提供一个不同的。implementation可以自由选择相应类型的任何in-memory representation。<br>
二进制格式在表中用长度、类型和内容描述指定。如果适用，将使用特定的枚举类型，因此在某些情况下，类型可能是自解释的。长度可以是以字节为单位的固定数字（例如32）、以位为单位的数字（例如7位）、长度选择（例如4 | 16）或包含范围（例如[0，100]）。开区间用[n，]表示最小长度n，没有指定最大长度。

整数<br>
协议使用四种有界无符号整数类型。有界指它们有一个上限，超过这个上限的加是没有定义的。整数类型支持模块化算法，*因此溢出wraps为零*。无符号表示其下限为0。没有使用到有符号整数类型。除非另有说明，否则所有整数类型的二进制编码都是一个固定宽度的字节序列，整数以big endian编码。
类型名称|C类型|长度|上限
---|:--:|:--:|:---:
Word8 |uint8_t| 1| 255（0xff）
Word16| uint16_t| 2| 65535（0xffff）
Word32 |uint32_t| 4| 4294967295（0xffffffff）
Word64 |uint64_t| 8| 18446744073709551615（0xffffffffffffffffffffff）

字符串<br>
字符串是用于人类可读文本的数据结构。字符串是字符的序列。*字符由一个非零宽度的Unicode码位和零或多个零宽度的Unicode码位组成*。可读的字符串以双引号（“）开始和结束，中间包含所有可读的字符。控制字符以同构的人类可读方式表示。即，每个控制字符对应一个人类可读的表示符，并且有从人类可读表示符到控制字符的映射。因此，在没有附加标记的情况下，不允许使用Unicode控制字符（U+240X）。
# 加密
加密模块包含与加密有关的所有函数和数据类型。包括随机数生成、加密和解密、密钥生成、对nonce的操作和生成随机nonce。
密钥<br>
加密数字是一个大的固定大小无符号（非负）整数。它的二进制编码是一个与编码字节大小完全相同的Big Endian整数。它的可读编码形式是base-16数字编码为字符串类型。Nacl的libnadium函数库提供sodium_bin2hex and sodium_hex2bin函数，用来帮助实现可读性编码。*Nacl中的in-memory编码的这些加密数字已经满足二进制编码的要求*，因此对于直接使用这些API的应用程序，二进制编码和解码是恒等函数。<br>
TOX使用四种密码：<br>
Type|	Bits|	Encoded byte size
---|:--:|:---:
Public Key|	256	|32
Secret Key|	256	|32
Combined Key|	256	|32
Nonce|	192	|24
密钥对<br>
密钥对是一对私钥钥和公钥。使用Nacl加密库的crypto-box-keypair函数生成新的密钥对。密钥对生成函数的任意两个独立调用必须返回唯一性的密钥对。有关详细信息，请参阅Nacl文档。<br>
公钥可以使用Nacl的crypto-scalarmult-base函数从私钥钥计算得出，该函数计算a standard group element 和私钥的scalar product。有关详细信息，，请参阅Nacl文档。<br>
Combined Key<br>
Combined Key是使用Nacl的crypto_box_beforenm函数使用私钥和公钥计算得到的。给定两个密钥对kp1（sk1，pk1）和kp2（sk2，pk2），从（sk1，pk2）计算得到的Combined Key等于从（sk2，pk1）计算得到的Combined Key。这样能实现对称加密，因为peers可以从自己的私钥和对方的公钥派生相同的共享钥(shared key)。<br>
在tox协议中，包是使用接收者的公钥和发送者的密钥加密的。接收者使用接收者的密钥和发送者的公钥解密数据包。<br>
事实上，相同的密钥被用来加密和解密两边的数据包，这意味着如果没有什么作为阻拦，被发送的数据包可以被*重放*回发送方。<br>
生成的共享钥(shared key)是加密/解密中占用资源最密集的部分，所以通过保存共享钥(shared key)并在以后尽可能多地重用共享钥(shared key)，可以大大减少资源的耗费。

Nonce<br>
随机数nonce使用Nacl的randombytes库的加密安全随机数生成器生成。<br>
nonce递增操作是将其interpreting为一个Big Endian数,后加1。如果nonce已是最大值，则递增后的值为0。<br>
协议的大多数部分使用随机的nonce。这样可以防止新的nonce与以前的nonce相关联。如果由于nonce的生成方式，可以将许多不同的数据包绑定在一起，那么可能会导致将DHT和onion announce数据包绑定在一起。*这将在系统中引入一个缺陷，即非好友可以将一些人的DHT key和long term keys绑定在一起。*

Box<br>
TOX协议两种不同文本类型：Plain Text和Cipher Text。Cipher Text可以通过不受信任的数据通道传输。Plain Text可以是Sensitive的，也可以是Non Sensitive的。Sensitive的Plain Text必须使用加密函数转换为Cipher Text，然后才能通过不受信任的数据通道传输。<br>
加密函数传入一个Combined Key、一个nonce和一个Plain Text，返回一个Cipher Text。它使用crypto_box_afternm进行加密。“用一个私钥、一个公钥和一个nonce加密”意思是：从私钥和公钥计算出combined key，然后用加密函数进行转换。<br>
解密函数传入一个Combined Key、一个nonce和一个Cipher Text,返回Plain Text或错误。用的是Nacl库的crypto_box_open_afternm。由于the cipher是对称的，加密函数也可以进行解密，但不会执行消息的身份验证，因此实现时要小心,不要用错了函数。<br>
crypto_box使用xsalsa20对称加密和poly1305身份验证。<br>
创建和处理请求的函数是某一类DHT数据包的加密和解密函数,用于将数据直接发送到其他DHT nodes。事实上，他们可能应该在DHT模块，但他们似乎更适合这里。TODO: What exactly are these functions?
# Node信息
## 传输协议
传输协议是一个传输层协议，直接位于Tox协议本身之下(Tox协议基于TCP和UDP)。Tox支持两种传输协议：UDP和TCP。传输协议的二进制表示占用一个位：0表示UDP，1表示TCP。如果编码为独立值，则该位存储在字节的最低有效位中。如果后面跟着其他bit-packed数据，它只占一个位。<br>
UDP的人类可读表示是UDP，TCP的人类可读表示是TCP。
## 主机地址
主机地址是IPv4或IPv6地址。IPv4地址的二进制表示是一个Big Endian 32位无符号整数（4字节）。对于ipv6地址，它的二进制表示是一个Big Endian 128位无符号整数（16字节）。主机地址类型的二进制表示是一个7位无符号整数，用来指定地址类型（2表示IPv4，10表示IPv6），后跟地址本身。<br>
因此，当与传输协议一起打包时，打包字节的第一位是协议，接下来的7位是地址。<br>
## 端口号
端口号是占16位的数字。它的二进制表示是一个16位的Big Endian无符号整数（2个字节）。
##　套接字地址
套接字地址是主机地址和端口号组成的对。与传输协议一起，能够提供足够的信息用来定位任何网络中主机上的端口。
## Ｎode信息（packed node格式）
Node信息数据结构包含传输协议、套接字地址和公钥。提供足够的信息，可以开启与该node通信。Node信息的二进制表示形式称为“packed node格式”。
Length|	Type|	Contents
---|:--:|:---
1 bit|	Transport Protocol|	UDP = 0, TCP = 1
7 bit|	Address Family	|2 = IPv4, 10 = IPv6
4 \| 16|	IP address	|4 bytes for IPv4, 16 bytes for IPv6
2|	Port Number	|Port number
32|	Public Key	|Node ID
packed node格式是一种将节点信息存储在一个小而易于传输的格式中的方法。要存储多个node，只需将另一个附加到前一个上：[packed node 1][packed node 2][...]。<br>
在packed node格式中，第一个字节（最高位是协议、其他7位是地址）称为IP Type。下表提供的信息，可用于简化协议实现。
IP Type|	Transport Protocol|	Address Family
---|:--:|:---
2（0x02）|UDP| IPv4
10（0x0A）|UDP| IPv6
130（0x82）|TCP| IPv4
138（0x8a）|TCP| IPv6
数字130用于IPv4 TCP中继，138用于指IPv6 TCP中继。
之所以是上述数字，是因为Linux上用于IPv4和IPv6的数字（AF_INET和AF_INET6的定义）是2和10。TCP号只是UDP号+128。
# Protocol包
Protocol包是顶层的Tox协议单元。所有其他类型的包都被包含在Protocol包中。Protocol包由包类型和payload组成。包类型的二进制表示是一个单字节（8位）。payload是一个任意的字节序列。
Length|	Type|	Contents
---|:--:|:---
1|	Packet Kind|	The packet kind identifier
[0,]|	Bytes|	Payload
这些顶层数据包可以通过多种方式传输，最常见的方式是使用UDP或TCP通过网络传输。协议本身不规定传输方法，实现协议时可以自由地使用其他传输方式，如WebRTC、IRC或pipes。<br>
在文档的其余部分中，定义了不同类型的Protocol包,指定了其包类型和Payload。*包类型在Payload描述中没有重复（TODO:实际上大多数是这样，但以后不会这样）。*<br>
在Protocol包的Payload内部，这些类型的包可以指定额外的包类型。例如，在Crypto Data包（0x1b）内，Messenger模块定义其用于消息传递、文件传输等的协议。顶层协议包本身不加密，Payload可能是加密过的。
## 数据包类型
下面是顶层类型的包的名称及其编号的详细列表。它们的Payload在各自章节中指定。章节的命名是包类型后面加括号,括号中是byte value，例如Ping Request (0x00)。
Byte value|	Packet Kind
---|:---
0x00|	Ping Request
0x01|	Ping Response
0x02|	Nodes Request
0x04|	Nodes Response
0x18|	Cookie Request
0x19|	Cookie Response
0x1a|	Crypto Handshake
0x1b|	Crypto Data
0x20|	DHT Request
0x21|	LAN Discovery
0x80|	Onion Request 0
0x81|	Onion Request 1
0x82|	Onion Request 2
0x83|	Announce Request
0x84|	Announce Response
0x85|	Onion Data Request
0x86|	Onion Data Response
0x8c|	Onion Response 3
0x8d|	Onion Response 2
0x8e|	Onion Response 1
0xf0|	Bootstrap Info
# DHT
DHT是Tox网络中所有nodes的自组织群。Tox网络中的一个nodes也称为“Tox node””。当我们谈论“peers”时，我们指的是除当前node（当前讨论的主角）外的任意nodes。DHT模块负责查node的IP和端口，并通过UDP直接建立路由,必要时通过hole punching。DHT仅在UDP上运行，因此仅在UDP启用时才能使用该模块。<br>
Tox DHT中的每个node都有一个称为DHT密钥对的临时密钥对，由DHT私钥和DHT公钥组成。DHT公钥可视为node地址。每次关闭或重新启动Tox实例时，都会更新DHT密钥对。具体实现可以选择更高频地更新密钥，但这样做会断开所有peers的连接。
好友的DHT公钥使用onion模块可以找到。一旦知道了朋友的DHT公钥，就可以使用DHT找到好友并通过UDP直接连接到好友。
## Distance
Distance是一个正整数。它的可读形式是一个base-16的数字。Distance（类型）is an ordered monoid with the associative binary operator + and the identity element 0.<br>
DHT使用一个度量方法来确定两个节点之间的距离。Distance类型是该度量方法的co-domain。Tox DHT当前使用的度量方法是nodes的公钥的xor：distance(x, y) = x XOR y。对于此计算，公钥被解释为Big Endian整数（请参见**加密**章节）。<br>
当我们说“相近node”时，我们的意思是它与目标node的Distance比与其他node的Distance小。<br>
协议实现时不需要提供Distance类型，因此它没有指定的二进制表示形式。例如，协议实现时不需要计算距离并将其与另一个距离进行比较，*而是可以选择将一对公钥作为Distance，并定义一个Distance顺序，而不需要计算完整的整数值。这是可行的，因为一旦在最重要的位中作出排序决定，其他的位就不会影响该决定。*
XOR是一个合适的度量，即它满足所需条件的要求：
1. 非负性distance(x, y) >= 0：由于公钥是加密数字，定义即为非负，所以它们的XOR必然是非负的。
2. Identity of indiscernibles sdistance(x, y) == 0 iff x == y：两个相等整数的XOR等于零。
3. 对称distance(x, y) == distance(y, x)：XOR是对称操作。
4. Subadditivity distance(x, z) <= distance(x, y) + distance(y, z)：follows from associativity, since x XOR z = x XOR (y XOR y) XOR z = distance(x, y) XOR distance(y, z) which is not greater than distance(x, y) + distance(y, z)。

此外，XOR还有一些其他有用的特性：
* 单向性：给定key x和距离d，存在一个且只有一个key y，使得distance(x, y) = d。<br>
这意味着重复的查找可能以相同的方式传递，因此使得缓存变得有意义的。<br>
资料来源：Maymounkov-Kademlia<br>

示例：给定三个nodes，其中keys为2、5和6：
* 2 XOR 5 = 7
* 2 XOR 6 = 4
* 5 XOR 2 = 7
* 5 XOR 6 = 3
* 6 XOR 2 = 4
* 6 XOR 5 = 3
距离2和5最近的node是6。距离6最近的node是5，距离是3。这个例子表明，对于整数加法来说很接近的key不一定对于XOR来说很近。
## 客户端列表
客户端列表是以给定的公钥作为基键的最多为k个的一个客户端列表,它是一组有序的nodes集合，最多可包含k个相近基键的nodes。列表元素按与基键的距离排序。因此，集合的第一个（最小）元素最接近该集合中的基键，最后一个（最大）元素最远。在客户端列表的整个生命周期中，最大值k和基键是常数不可改变。<br>
当客户端列表包含的nodes数是列表的最大大小时，客户端列表已满。<br>
如果客户端列表未满或node的公钥与基键的距离小于基键和当前列表中所有nodes的最大距离，则node可写入该列表。<br>
如果一个节点是可写入的，但客户端列表是满的，那么将删除与基键距离最大的已存在列表中的node，以使大小保持在配置的最大大小以下。<br>
添加key已存在的node到客户端列表会更新该node信息。删除客户端列表中不存在node信息无效。因此，允许删除节点两次，其效果与删除节点一次相同。<br>
客户端列表的排序是与基键的距离的排序。也就是说，按照距离度量方法,列表中第一个节点是最近的，最后一个节点是最远的。
## K-buckets
k-buckets是一种数据结构，用于高效地存储靠近某个键（称为基键）的一组节点。基键在k-buckets实例的整个生命周期中都是常量。<br>
k-buckets是从0<=n<256的小整数到最大值（k）的客户端列表的map。每个客户端列表称为（k-）bucket。一个k-buckets配有一个基键，每个buckets都有这个键作为基键。k被称为bucket大小。默认的bucket大小为8。选择一个大的bucket可提高找到peers的速度。<br>
上面的数字n是bucket索引。它是一个范围为[0，255]的非负整数，即8位无符号整数的范围。
### Bucket索引
bucket的索引可以使用以下函数计算：bucketIndex(baseKey, nodeKey) = 255 - log_2(distance(baseKey, nodeKey))。当basekey==nodekey时，此函数没有定义，即k-buckets永远不会包含有关基本节点的节点信息。<br>
因此，每个k-bucket只包含满足如下描述的node的信息：如果键为nodekey的节点位于索引为n的k-bucket中，那么bucketIndex(baseKey, nodeKey) == n。因此，n’th k-bucket包含到基node的距离在[2^n，2^（n+1）-1]范围内的node。<br>
通过确定两个keys的第一个不同的位（从最高有效位开始）可以快速的计算出Bucket索引。比如，当前DHT key以0x80开头时，如果bucket列表中已有 node的key以0x40开头，那么该bucket中该node的索引为0。如果第二位不同，则Bucket索引为1。如果键几乎完全相等，只有最后一位不同，则Bucket索引为255。
### k-buckets的方法
TODO：这与kademlia的least-recently-seen eviction policy不同；为什么选择现有的解决方案，它如何影响安全性、性能和对病毒的抵抗力？原论文认为，对老的活动节点的*偏好*会导致更好的持久性和对基本DDoS攻击的抵抗力；<br>
涉及单个node的k-buckets实例上的任何更新或查找操作都需要我们首先计算该node的bucket索引。包含nodekey==basekey的node信息的更新无效。如果更新导致一个空bucket，则该bucket将从map中删除。<br>
将node添加到k-bucket或从k-bucket中删除node操作，是对索引为该node的公钥的客户端列表bucket执行相应的操作，但将新node添加到已满的bucket是无效的。如果相应的bucket未满，则认为node可写入。<br>
k-buckets实例的Iteration order是按照与基键的距离排序。也就是说，按照某个距离度量规则，在iteration中第一个出现的节点是最近的，最后一个节点是最远的。
## DHT node数据
每个DHT node都包含以下数据：
* DHT密钥对：用于与其他DHT node通信的密钥对。在DHT node的整个生命周期中，它是不可变的。
* DHT相近列表：一组靠近DHT公钥（DHT密钥对的公开部分）的node信息。相近列表采用k-buckets数据结构形式，以DHT公钥作为基键。
* DHT搜索列表：DHT node所搜索的nodes的公钥列表，与DHT搜索entry相关。

使用密钥对初始化DHT node数据，该密钥对存储为DHT密钥对，并作为相近列表的基密钥。相近列表和搜索列表都初始化为空。
### DHT搜索Entry
DHT搜索Entry包含一个客户端列表，其中基键是搜索目标node的公钥。一旦找到搜索目标node，它也会存储在搜索Entry中。<br>
客户端列表最大设置为8。（必须与相近列表的bucket大小相同或更小，以确保找到的所有最近的peers都知道搜索目标节点（TODO（ZUGZ）：此参数不清晰。）。<br>
因此，DHT节点数据包含相近列表中每个bucket索引的一个客户端列表，以及每个DHT搜索Entry的一个客户端列表。这些列表之间不需要满足互斥:一个node可能同时位于多个客户端列表中。<br>
使用搜索目标的公钥初始化搜索Entry。搜索Entry所包含的对应客户端列表初始化为空。
###　DHT节点数据方法
将搜索键添加到DHT node 数据将在“搜索node”列表中创建一个空条目。如果公钥的搜索条目已经存在，则“添加”操作无效。<br>
删除搜索键将从内存中删除其搜索entry和所有关联的数据结构。<br>
相近列表和搜索entry被称为DHT数据的node列表。<br>
DHT数据的iteration order是首先处理相近列表k-bucket，*然后是搜索列表entry client列表*。每一个都遵循相应规范中的迭代顺序。<br>
如果node信息存在于相近列表或至少一个搜索条目中，则认为它包含在DHT数据中。<br>
DHT数据的大小被定义为它包含的node信息数，计数不去重：同一node信息可统计多次，例如在“相近列表”和各种搜索entry中，按它们出现的次数计数。搜索键不直接计入数据大小。所以数据的大小是相近列表和搜索Entry的大小之和。<br>
数据的大小与后文中的修剪算法有关，这个算法决定何时删除node信息以及何时从过时的node请求ping。搜索键,一旦添加，就不会自动被这个修剪算法处理。<br>
向DHT数据添加node信息是通过将node添加到DHT数据中的每个node列表来完成的。<br>
将node信息添加到DHT数据时，将更新该node公钥的搜索entry（如果存在），来包含此node信息。所有包含有此node信息的k-bucket和客户端列表也将被更新。更新算法见相应规范。但是，如果node信息是与搜索entry关联的node（即正在搜索的节点），则不会将其添加到搜索entry中。<br>
从DHT 数据中删除node信息会将其从所有k-bucket中删除。如果存在此删除node公钥的搜索entry，则该搜索entry中的node信息将被unset。搜索entry本身不会被删除。
## 自组织
每个DHT peer连接到与自己的DHT公钥最近的任意数量的peer及一些很远的peer即是DHT的自组织。<br>
如果网络中的每一个peer都知道DHT公钥最接近自己DHT公钥的peer，那么为了找到一个具有公钥X的特定peer，一个peer只需要递归地向DHT中已知的具有最接近X的DHT公钥的peer询问。最终，会找到在DHT中最接近该peer的peer，如果该peer处于在线状态，该peer可被找到。
## DHT数据包
DHT数据包包含发送方的DHT公钥、加密用的Nonce和加密的payload。payload使用发送方的DHT私钥、接收方的DHT公钥以及随数据包一起发送的Nonce三者来加密。DHT数据包在协议数据包中以不同的数据包类型发送。
Length|	Type|	Contents
---|:--|:--
32|	Public Key|	Sender DHT Public Key
24|	Nonce|	Random nonce
[16,]|	Bytes|	Encrypted payload
加密的payload至少有16个字节，因为加密包括16个字节的MAC。因此，16字节的有效负载将是空消息。DHT协议实际上从不发送空消息，因此实际上ping的包最小是27字节。
## RPC服务
一个DHT RPC服务由请求包和响应包组成。DHT RPC数据包包含有payload和请求ID。此ID是一个64位无符号整数，用于区别不同请求的响应。
### 对RPC请求的答复
对请求包的答复即是响应包，响应包中的请求ID设置为与请求包中的请求ID相同。如果响应是对最近发送的请求的第一个收到的响应，并且请求发出到收到时间足够短,即在服务设定的时间限制内，则接受响应。<br>
DHT RPC数据包在DHT数据包中加密和传输。
Length|	Type|	Contents
---|:--|---
[0,]|	Bytes|	Payload
8|	uint64_t|	Request ID
最小payload大小是0，但实际上最小的有意义的payload大小是1。由于在两个通信方向上都使用相同的对称密钥，因此，如果加密请求包含相同的明文，则该请求将是有效的加密响应。<br>
所以使用RPC数据包的协议的一个注意点是使请求payload不是有效的响应payload。例如，ping数据包带有一个布尔标志，指示payload是请求还是响应。<br>
请求ID提供了一些抵抗replay攻击的能力。如果没有请求ID，攻击者很容易replay旧的响应，从而向节点提供过时的信息。应为发送的每个请求随机生成请求ID。
### Ping服务
ping服务用于检查node是否响应。<br>
一个ping包payload只包含一个布尔值，说明它是请求还是响应。<br>
加密的payload中添加了一个字节的布尔值，以防止peer在不解密数据包和加密一个新数据包的情况下从ping请求创建了一个有效的ping响应。由于使用了对称加密，加密的ping响应would be byte-wise equal to the Ping Request without the discriminator byte.。
Length|	Type|	Contents
---|:--|---
1|	Bool|	Response flag: 0x00 for Request, 0x01 for Response
### Ping请求（0x00）
ping请求是一个响应标志设置为false的ping包。当接收到ping请求并成功解密时，会创建一个ping响应包并将其发送回请求者。
### Ping响应（0x01）
ping响应是一个ping包，响应标志设置为true。
### node服务
nodes服务用于查询其他DHT node，以获取他们知道的最接近所请求node的最多4个node。<br>
DHT node RPC服务使用packed Node格式。<br>
当以packed node格式发送nodes时，DHT模块中仅使用UDP协议（IP类型2和10）。这是因为TCP协议用于发送TCP relay信息，及DHT仅用UDP。
### Nodes请求（0x02）
Length|	Type|	Contents
---|:--|:--
32	|Public Key	| Requested DHT Public Key
请求中发送的DHT公钥是发送方正在搜索的公钥。
### Node响应（0x04）
Length|	Type|	Contents
---|:--|:--
1	|Int|	 Number of nodes in the response (maximum 4)
[39, 204]|	Node Infos|	Nodes in Packed Node Format
一个IPv4 node是39个字节，一个IPv6 node是51个字节，所以packed node信息最大是51*4=204个字节。<br>
node响应应该包含响应发送者在其已知node列表中的4个最近的node。
## DHT方法
### DHT初始化
新的DHT node会初始化为一个DHT数据，数据包括有一个新的随机密钥对、一个空的相近列表和一个包含两个空搜索entry的搜索列表，用于搜索新的随机密钥对的公钥。
### 定期发送节点请求
对于处于DHT数据的每个node列表，每20秒我们向列表上的随机的一个node发送一个node请求，搜索列表的基键。
当node列表第一次被node填充时，我们会快速连续发送5个这样的随机node请求。<br>
选择随机节点是因为如果能够预测哪个一个node将向下一个node发送请求可能会使一些破坏网络的攻击变得更容易，因为它添加了一个可能的攻击vector。<br>
此外，我们通过发送一个node请求来定期检查每个node的响应：对于DHT数据中的每个node列表，我们每60秒发送一个node请求，搜索列表的基键。我们从DHT数据中删除任何我们一直无法从中接收node响应的node。<br>
c-toxcore对检查和超时的实现：为每个列表中的每个node维护最后检查的时间。将node添加到列表时，如果这样做会将node从列表中逐出，则最后检查时间设置为被逐出node的最后检查的时间，否则设置为0。这包括更新已经存在的node。我们在122秒内没有收到node响应的node被认为是坏的；它们仍然处于DHT数据中，但是在DHT数据添加时优先被覆盖，并且对于除上述每60s一次检查之外的所有操作都被忽略。如果我们在182秒内没有收到node响应，那么不会再检查该node。因此在node损坏后会发送一个检查。在特殊情况下，相近列表中的每个node都是坏的时，它们都会被再检查一次。<br>
hs-toxcore检查和超时的实现：在DHT数据中，我们在每个node列表的每个node上维护最后检查时间戳和检查计数器。将node添加到列表时，这两个分别设置为当前时间和0。这包括更新已经存在的node。我们定期地筛查列表上的node，对于每一个需要检查的node，我们做一下工作：检查它，更新时间戳，增加计数器，如果计数器变为2，则从列表中删除该node。这与c-toxcore的操作非常接近，但要简单得多。TODO:目前，如果相近列表变为空，hs-toxcore不会做任何尝试来恢复。我们可以维护一个最近从node听到的消息的单独列表，如果相近列表变为空，就用它重新填充相近列表。
### 处理node响应数据包
当我们收到一个有效的node响应包时，我们首先检查它是否是对node请求的响应，然后检查是我们在过去60秒内将该请求发送到接收响应的节点的，并且没有收到过此请求的响应。如果此检查失败，则忽略数据包。如果检查成功，首先我们将发送响应的node添加到DHT数据中。然后，对于响应中列出的每个node以及DHT数据中的每个node列表中当前不包含该node并且该node是可entry的列表，我们向该node发送一个node请求，请求的公钥是node列表的基键。<br>
协议的具体实现中可以选择不发送每个这样的node请求。（c-toxcore每50毫秒每个列表只发送这么多（8个用于相近列表，4个用于搜索entry），最接近基键的优先）。
### 处理node请求数据包
当我们从另一个node接收到一个node请求数据包时，我们用一个node响应数据包进行回复，该数据包中包含4个处于DHT数据的node，这4个node最接近数据包中的公钥。如果数据中的node少于4个，我们将使用数据中的所有node进行回复。如果数据中没有node，则不发送回复。
我们也会在适当的时候发送一个ping请求；请参见下面的内容。
### 处理ping请求包
当接收到一个有效的ping请求包时，我们用ping响应进行回复。<br>
我们也会在适当的时候发送一个ping请求；请参见下面的内容。<br>
### 处理ping响应包
当我们收到一个有效的ping响应包时，我们首先检查它是否是对ping请求的响应，以及是否是我们在最近5秒钟内将该请求发送到接收响应的node的，并且没有收到过响应。如果检查失败，则忽略数据包。如果检查成功，我们将发送响应的node添加到DHT数据中。
### 发送ping请求
当我们收到一个node请求或一个ping请求时，除了上面描述的处理之外，我们有时还会发送一个ping请求。也就是说，如果节点可以entry相近列表，并且不在相近列表中，我们会向发送数据包的node发送一个ping请求。协议具体实现可以（TODO:必须？）选择不发送每一个都发送这种ping请求.（C-Toxcore每2秒最多发送32次，偏向近的节点。）
## DHT请求数据包
DHT请求数据包用于通过第三方node将加密数据从发送方路由到另一个node（称为数据包的收件人）。<br>
DHT请求数据包作为具有相应数据包类型的协议数据包的payload发送。它包含收件人的DHT公钥作为收件地址和收件人要接收的DHT包。
Length	|Type|	Contents
---|:--|:--
32|	Public Key	|Addressee DHT Public Key
[72,]|	DHT Packet|	DHT Packet
### 处理DHT请求包
接收DHT请求包的DHT node检查收件人公钥是否为其DHT公钥。如果是，他们将解密并处理数据包。否则，他们将检查收件人DHT公钥是否是其相近列表中某个node的DHT公钥。如果不是，他们会丢掉包裹。如果是的话，他们会将未更改的数据包转发到该DHT node。<br>
DHT请求数据包用于DHT公钥数据包（参见onion）和NAT Ping数据包。
### NAT Ping数据包
一个NAT Ping包作为DHT请求包的payload发送。
我们使用NAT Ping包来查看我们没有直接连接到的好友是否在线并准备好进行hole punching。<br>
Nat Ping请求
Length|	Contents
---|:--
1	|uint8_t (0xfe)
1|	uint8_t (0x00)
8|	uint64_t random number
Nat Ping响应
Length|	Contents
---|---
1|	uint8_t (0xfe)
1|	uint8_t (0x01)
8|	uint64_t random number (the same that was received in request)）
TODO:处理这些包。
### 不同的设置对性能的影响
如果增加k-bucket的bucket大小，相同数量的node存在所需检查的数据包总量就变大，这会增加带宽使用，但可靠性会提高。如果node数量减少，可靠性和带宽的使用都会下降。可靠性和节点数量之间存在这种关系的原因是，如果我们假定并不是每个node都打开了其UDP端口或某些node位于cone NAT之后，则意味着这些开UDP的node都必须能存储一定数量的restrictive NATs之后的node，以便其他node能够找到那些restrictive NATs后面的node。例如，如果总共8个node有7个在restrictive NATs后，那么使用1个node就不够了，因为其中一些node在网络中找不到的可能性太高。<br>
TODO（zugz）：这似乎是一个来解决这个问题的相当浪费的方法。<br>
如果[缩短?]ping时间限制和ping之间的延迟，则会减少带宽使用，但会增加仍存储在列表中的断开连接node的数量。减少这些延迟会起到相反的作用。<br>
如果增大DHT搜索entry客户端列表的大小8，则会增加带宽使用量，可能会提高symmetric NATs上的hole punching效率（需要猜测更多端口，请参阅hole punching），并可能提高可靠性。降低这个数字会产生相反的效果。<br>
toxcore列表中的超时限制和node数量是在总用户量很少的状态下选择的，可能不是最佳值。behavior情况也类似,太简单，需要改进才能使网络更好地抵抗sybil攻击。<br>
TODO:考虑为常量提供最小值和最大值。
## NATS
我们假设peer可以直接访问，或者位于三种NAT类型的其中一种的后面：
Cone NATs：为NAT后面的每个UDP套接字分配一个完整的端口；从Internet发送到该分配端口的发自任何IP/端口的任何数据包的都将转发到该分配端口后面的套接字。<br>
Restricted Cone NATs：为NAT后面的每个UDP套接字分配一个完整的端口。但是，它只转发UDP套接字发送过数据包的IP的数据包。<br>
Symmetric NATs：最糟糕的一种NAT，它们为接收数据包的每个IP/端口分配一个新端口。它们将接收一个UDP数据包的每个新peer视为一个“连接”，并且只转发来自该“连接”的IP/端口的数据包。
### Hole punching
在正常cone NATs上Hole punching仅通过DHT的功能实现。<br>
如果DHT中距离好友最近的8个peer中有一半以上返回了好友的IP/端口，我们会向每个返回的IP/端口发送一个ping请求，但没有得到响应。如果我们已经向假设属于好友的4个IP/端口发送了4个ping请求，但没有得到响应，那么Toxcore开始Hole punching。toxcore采用数字8和4，是基于在总用户量很少的状态下选择的，因此可能不是最合适的数字。<br>
在开始Hole punching之前，peer会通过说他们知道这个好友的peers发送一个NAT ping包给这个好友。如果收到具有相同随机数的NAT Ping响应，则开始Hole punching。<br>
如果收到Nat Ping请求，我们将首先检查它是否来自好友。如果不是好友送的，扔掉。如果来自好友，那么与请求中相同的8字节数的响应将通过知道发送请求的好友是谁的node发送回去。If no nodes from the friend are known, the packet will be dropped。<br>
因此，接收NAT Ping响应意味着好友既在线又正在地搜索我们，因为这是他们知道 知道我们的节点的唯一方式。这很重要，因为Hole punching只有在好友主动联系我们的时候才有效。<br>
NAT Ping请求在ToxCore中每3秒发送一次，如果在6秒钟内没有收到响应，则Hole punching将停止。以更长的时间间隔发送它们可能会增加其他node脱机的可能性，并且在Hole punching中发送的ping数据包被发送到dead peer，但会减少带宽使用。减少间隔将产生相反的效果。<br>
有2种情况toxcore处理Hole punching。第一种情况是，如果每4+peer返回相同的IP和端口。第二种情况是4+peer返回相同的IP，但端口不同。<br>
可能出现的第三种情况是peer返回不同的IP和端口。只有当好友在一个不能Hole punch到的very restrictive NAT后面，或者该peer最近连接到另一个Internet连接并且一些peers仍然存储旧的[?]时，这种情况才会发生。由于第一个选项我们无能为力，建议只使用peers返回最常见IP，并忽略其他IP/端口。<br>
在peers返回相同的IP和端口的情况下，这意味着好友在restricted cone NAT上。这些类型的NAT可以通过让好友向我们的公共IP/端口发送一个包来Hole punch。这时Hole punch可以很容易实现，我们应该持续定期向该IP/端口发送DHT ping包，直到得到ping响应。这将会成功，因为好友正在DHT中搜索我们，会找到我们，并将一个包发送给我们的公共IP/端口（或尝试Hole punch），从而建立连接。<br>
对于peers不返回相同端口的情况，这意味着此peer于symmetric NAT上。一些symmetric NAT按顺序打开端口，因此此peer返回的端口可能类似于：1345,1347,1389,1395。对这些NAT进行Hole punch的方法是，尝试猜测哪些端口更可能被此peer使用来尝试向我们发送ping请求,并向这些端口发送一些ping请求。Toxcore只是尝试每个返回端口附近的所有端口（例如：对于之前的4个端口，它将尝试：1345、1347、1389、1395、1346、1348、1390、1396、1344、1346…）逐渐地越来越远，不得不说，尽管可行，但是此方法可以改进。使用此方法时，Toxcore将每3秒尝试多达48个端口，直到两个peer建立连接。在5次尝试之后，toxcore会在继续尝试下去的同时,开始尝试其他端口,从1024端口开始（每次48个），也就是toxcore总尝试次数会加倍。这是因为我注意到，对于某些symmetric NAT，这样似乎可以成功，很可能是因为许多NAT都从1024端口重新开始了计数。<br>
增加每秒尝试的端口数量将使Hole punch速度加快，但由于在短时间内将大量数据包发送到不同的IP，因此可能会DoS NATs。减少它会使Hole punch速度变慢。<br>
这在两个peer有不同NAT的情况下也是可行的。例如，如果A和B试图连接彼此：A是symmetric NAT，B是restricted cone NAT。A将检测到B是restricted cone NAT，并继续向他的一个IP/端口发送ping包。B将检测到A是symmetric NAT，并将数据包发送给它，尝试猜测他的端口。如果B设法猜测A正在用来发送数据包端口，它们将连接在一起。
## DHT Bootstrap Info (0xf0)
Bootstrap nodes是具有稳定的DHT公钥的常规Tox nodes。这意味着DHT公钥不会在重新启动时更改。DHT引导节点还有一个额外的请求类型：Bootstrap信息。请求只是一个长度为78字节的包，其中第一个字节是0xf0。其他字节将被忽略。
响应格式如下：
Length|	Type|	Contents
---|:--|---
4|	Word32|	 Bootstrap node version
256|	Bytes|	 Message of the day
# LAN discovery
LAN discovery是一种发现本地网络上的Tox peers的方法。如果两个tox朋友在一个本地网络上，他们最有效的交流方式就是使用本地网络。如果在存在一个tox客户机的本地网络上打开tox客户机，那么好方式应该是使用本地网络上的tox客户机bootstrap到网络。这就是LAN Discovery的目标。<br>
LAN discovery从默认Tox UDP端口（33445）通过toxcore UDP套接字发送UDP包到内部ipv4接口广播地址、全局广播地址（255.255.255.255）和ipv6上的多播地址（ff02:：1）。
LAN discovery数据包：
Length|	Contents
---|:--
1	|uint8_t (33)
32	|DHT public key
LAN discovery数据包包含发件人的DHT公钥。当收到LAN discovery数据包时，DHT GET nodes数据包将发送给数据包的发送方。这意味着DHT实例将bootstrap自己到每一个它从中接收到这样的一个数据包的peer。通过这种机制，tox客户端将从运行在本地网络上的其他tox客户机自动bootstrap自己。<br>
启用后，Toxcore每10秒发送一次这些包，以保持低延迟。数据包可以每60秒发送一次，但这会使网络上的peer查找速度慢6倍。<br>
当DHT将LAN地址优先于DHT peer的非LAN地址时，LAN discovery使本地网络上的两个朋友能够相互查找。从peer成功发送get node request/bootstrapping也应该将它们添加到DHT peer列表中,如果我们正在搜索他们。如果收到带有我们正在搜索的DHT公钥的LAN discovery数据包，则不能立即添加peer，因为没有加密证据证明此数据包是合法的，并且不是恶意创建的。意思是必须发送一个DHT get node或ping数据包，并且必须发送并收到有效的响应，然后才能说找到了该peer。
LAN discovery是Tox如何处理并让一切都在局域网中发挥作用。
# Messenger
Messenger是所有其他模块顶层的模块。它在toxcore模块中位于friend_connection之上。<br>
messenger负责使用friend_connection提供的连接来发送和接收消息。该模块为好友提供了一种连接方式，并使其可用作即时通讯。例如，messenger允许用户设置昵称和状态，然后在朋友上线时将其发送给他们。它还允许用户向好友发送消息，并在较底层的friend_connection模块上构建即时通信系统。<br>
messenger提供了两种添加好友的方法。第一种方法是只使用其长期公钥添加好友，当需要添加朋友时，但出于某种原因不能发送好友申请请求时使用此方法。好友只能添加。此方法最常用于接受朋友请求，但也可以用于其他情形。如果两个朋友使用此功能互相添加，他们将互相连接。使用此方法添加朋友只需添加朋友到friend_connection，并在Messenger中为朋友创建一个新的朋友entry。<br>
messenger提供了两种添加好友的方法。第一种方法是只使用其长期公钥添加好友，当需要添加朋友时，但出于某种原因不能发送好友申请请求时使用此方法。只能添加。此方法最常用于接受朋友请求，但也可以用于其他方式。如果两个朋友使用此功能互相添加，他们将互相连接。使用此方法添加朋友只需添加朋友到朋友的连接，并在Messenger中为朋友创建一个新的朋友条目。
tox id用于识别同龄人，以便将他们添加为tox中的朋友。为了添加朋友，tox用户必须具有朋友的tox id。tox id包含对等机的长期公钥（32字节），后跟4字节nospam（请参阅：friend_requests）值和2字节xor校验和。将tox id发送给其他人的方法取决于用户和客户机，但建议的方法是使用十六进制格式对其进行编码，并让用户使用其他程序手动将其发送给朋友。
毒性ID：
托克斯身份证
长度内容
32长期公钥
4诺西泮
2校验和
校验和的计算方法是用后两个字节对ID的前两个字节进行异或运算，然后再对下两个字节进行异或运算，直到所有36个字节都被异或运算。然后将结果附加到末尾以形成毒物ID。
用户必须确保在传输过程中不会截获并用不同的tox id替换tox id，这意味着朋友将连接到恶意人员而不是用户，尽管采取了合理的预防措施，因为这超出了tox的范围。Tox假定用户已确保使用正确的Tox ID（属于目标用户）添加朋友。
第二种添加朋友的方法是使用他们的tox id和在朋友请求中发送的消息。这种添加朋友的方法将尝试向添加了tox id的对等端发送一个带有设置消息的朋友请求。该方法与第一个方法类似，只是友元请求是经过精心设计并发送给另一个对等方的。
当与某个信使朋友相关联的朋友连接联机时，会向他们发送一个联机数据包。只有在接收到联机数据包时，才会将朋友设置为联机。
一