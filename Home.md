# 介绍

本文件是TOX协议规范文档以及实现该协议所需的所有支持模块。本文件的目标是提供必要的指导，保证完整正确地实现该协议。
## 主旨
本节概述了Tox的目标及非目标,本节内容有：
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
加密的payload中添加了一个字节的布尔值，以防止peer在不解密数据包和加密一个新数据包的情况下从ping请求创建了一个有效的ping响应。由于使用了对称加密，加密的ping响应would be byte-wise equal to the Ping Request without the discriminator byte。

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
tox id用于识别peers，以便将他们添加为Tox好友。为了添加好友，Tox用户必须具有朋友的Tox id。tox id包含peer的长期公钥（32字节），后跟4字节nospam（请参阅：friend_requests）值和2字节XOR checksum。Ttox id发送给其他人的方法取决于用户和客户端，不过建议使用十六进制格式对其进行编码，并让用户使用其他程序/软件手动将其发送给朋友。<br>
Tox ID：

Length|	Contents
---|:--
32	|long term public key
4	|nospam
2	|checksum

checksum的计算方法是用后两个字节对ID的前两个字节进行XOR运算，然后再对下两个字节进行XOTR运算，直到所有36个字节都被XOR运算到一起。然后将结果附加到末尾以形成TOX ID。<br>
用户使用其他程序/软件手动发送Tox ID时必须确保在传输过程中不会截获Tox id后替换为别的Tox id，这意味着朋友将连接到恶意人员而不是用户，尽管采取了合理的预防措施，因为这超出了tox的范围。Tox假定用户已确保使用正确的Tox ID（属于目标用户）来添加的好友。<br>
第二种添加好友的方法是使用他们的Tox id并同时在好友请求中附送一条消息。这种添加好友的方法将尝试向添加了Tox id的peer发送一个带有设置消息的好友请求。该方法与第一个方法类似，只是好友请求是经过精心设计并发送给另一个peer的。<br>
当与某个Messenger好友相关联的好友连接上线时，会向他们发送一个在线数据包。只有在接收到上线数据包时，才会将朋友设置为在线。<br>
一旦一个好友上线，Messenger将停止向该好友友发送朋友请求（如果是发送给这个好友的话），因为这些请求对该好友来说是多余的。<br>
如果好友下线或从好友接收到此好友的OFFLINE数据包，则将此好友设置为离线。<br>
使用连接到好友的在线好友连接将Messenger packets发送给好友。<br>
如果messenger需要检查后续列表中的任何non lossy packets 是否被朋友接收到，例如，为了implement receipts for文本消息，可以使用net_crypto。应该记下用于发送数据包的net_crypto数据包编号，稍后用net_crypto检查，以查看发送数组的bottom是否在该数据包编号之后。如果是，那么好友已经收到了。请注意，长时间后，网络加密数据包编号可能溢出，因此应在同一好友连接中,最多每发送2**32个net_crypto数据包就应该进行检查。<br>
动作消息和普通文本消息的Message receipts是通过将每个消息的net_crypto包编号以及receipt编号添加到每个好友发送时拥有的链接列表的顶部来实现的。每个messenger循环，从底部读取entries，然后删除entries并将其传递给client，直到到达指向一个尚未被其他人接收到的数据包的entry，此时该条目停止。<br>
Messager数据包列表：<br>
ONLINE<br>
长度:1 byte

Length|	Contents
---|:--
1	|uint8_t (0x18)

建立连接后发送给朋友，告诉他们在好友列表中将我们标记为在线。此数据包和OFFLINE数据包是必需的，因为这样才可以与群聊中的的非好友建立friend_connections。这两个包用于区分这些peers,分别为通过群聊连接到用户的peer和应该在好友列表中标记为在线的已添加好友。<br>
当收到此数据包时，messenger将显示peer处于在线状态。
OFFLINE
length:1 byte

Length|	Contents
---|:--
1	|uint8_t (0x19)

当删除好友的时候发送这个数据包,防止当一个前好友从群聊中和我们产生联系时看到我们的状态为在线。
在收到这个数据包时，Messenger将把这个peer展示为离线。
NICKNAME
长度: 1 - 129 bytes.

Length|	Contents
---|:--
1	|uint8_t (0x30)
[0, 128]|	Nickname as a UTF8 byte string

用于将peer的昵称发送给其他人。这个包应该每个朋友每次上线时都发送一次，每次修改昵称时也要发送。
STATUSMESSAGE
长度: 1 - 1008 bytes

Length	|Contents
---|:--
1|	 uint8_t (0x31)
[0, 1007]|	Status message as a UTF8 byte string

用于将peer的状态信息发送给其他人。每次好友上线时以及每次状态信息更改时，都应将此数据包发送给他们。
USERSTATUS
长度: 2 bytes

Length|	Contents
1	|uint8_t (0x32)
1|	uint8_t status (0 = online, 1 = away, 2 = busy)

用于将peer的用户状态发送给其他人。每次朋友上线时，以及每次用户状态改变时，都应将此数据包发送给他们。
TYPING
长度: 2 bytes

Length|	Contents
---|:--
1|	uint8_t (0x33)
1|	uint8_t typing status (0 = not typing, 1 = typing)

用来通知一个好友当前用户是否在输入中.<br>
MESSAGE

Length|	Contents
---|:--
1|	uint8_t (0x40)
[0, 1372]|	Message as a UTF8 byte string

用来发送一个普通文字信息给好友<br>
ACCTION

Length|	Contents
---|:--
1|	uint8_t (0x41)
[0, 1372]|	Action message as a UTF8 byte string

用来发送action message(像一个IRC action)给好友.<br>
MSI

Length|	Contents
---|:--
1|	uint8_t (0x45)
?|	data

为 Tox AV 预留
### 文件传输相关数据包
FILE_SENDREQUEST

Length|	Contents
---|:--
1|	uint8_t (0x50)
1|	uint8_t file number
4|	uint32_t file type
8|	uint64_t file size
32|	file id (32 bytes)
[0, 255]|	filename as a UTF8 byte string

注:文件类型和文件大小以big endian/network byte格式发送
FILE_CONTROL
长度:如果 control_type isn't seek 4 bytes, 如果control_type is seek 8 bytes.

Length|	Contents
---|:--
1|	uint8_t (0x51)
1|	uint8_t send_receive
1|	uint8_t file number
1|	uint8_t control_type
8|	uint64_t seek parameter

send_receive如果控件以发送的文件为目标（由peer发送文件控件）则为0；如果控件以接收的文件为目标，则为1。<br>
control_type可以是：0=accept，1=pause，2=kill，3=seek。<br>
seek参数仅在control_type为seek（3）时包含。<br>
请注意，如果包含seek参数，它将以big endian/nerwork二进制格式发送。<br>
FILE_DATA<br>
长度：2到1373字节。

Length|	Contents
---|:--
1|	uint8_t (0x52)
1|	uint8_t file number
[0, 1371]|	file data piece

文件通过文件传输在TOX中传输。<br>
要初始化一个文件传输，发起好友将创建一个FILE_SENDREQUEST包，并将其发送给接收要初始化的文件传输的好友。<br>
FILE_SENDREQUEST包的第一部分是文件号。文件编号是用于标识此文件传输的编号。由于文件号由一个1字节的数字表示，tox可以同时发送给朋友的文件的最大数量是256。每个朋友可同时传输256个文件应该足够了，如果有更多的文件需要发送，客户端可以使用诸如queueing files之类的小花招。<br>
每个朋友256个传出文件意味着，如果传入和传出文件传输同时计数，则两个用户之间最多有512个并发文件传输。<br>
由于文件号用于标识文件传输，因此在创建新的传出文件传输时，tox实例必须确保使用不同于将另一个传出文件传输到同一个朋友的文件号。文件编号由文件发送者选择，在文件传输的整个过程中保持不变。文件号被FILE_CONTROL和FILE_DATA包用来标识这些数据包用于哪个文件传输。<br>
文件传输请求的第二部分是文件类型。这只是一个标识文件类型的数字。例如，tox.h将文件类型0定义为普通文件，将类型1定义为avatar，这意味着tox客户机应将该文件用作avatar。文件类型不会以任何方式影响文件的传输方式或文件传输行为。它由tox客户端设置，在不触碰文件内容的情况下创建文件传输并发送给好友。<br>
文件大小指示要传输的文件的总大小。文件大小为uint64_max（uint64_t中的最大值）表示文件大小不确定或未知。例如，如果有人想使用tox文件传输来传输数据流，他们会将文件大小设置为uint64_max。大小为0的文件是有效的，其行为与正常的文件传输完全相同。<br>
文件ID为32个字节，可用于唯一标识文件传输。例如，avatar传输使用它作为avatar的hash，这样接收者就可以检查他们是否已经有了好友的avatar，这样可以节省带宽。它还用于识别ToxCore重新启动过程中的中断文件传输（有关更多信息，请参阅tox.h的文件传输部分）。文件传输模块不关心文件ID是什么，因为它只被上部模块使用。<br>
文件传输的最后一部分是可选的文件名，用于告诉接收者文件名。<br>
当接收到一个FILE_SENDREQUEST包时，特定模块将验证并将信息发送给tox客户端，该客户端决定是否接受该文件传输。<br>
要拒绝或取消文件传输，他们将发送一个control_type 2（kill）的FILE_CONTROL包。<br>
FILE_CONTROL包用于控制文件传输。FILE_CONTROL包用于接受/取消暂停、暂停、终止/取消和查找文件传输。control_type参数代表文件控制包的作用。<br>
send_receive和文件号用于标识特定的文件传输。由于传出和传入文件的文件号彼此不相关，因此send_receive参数用于标识文件号是属于正在发送的文件还是正在接收的文件。如果send_receive为0，则文件号对应于用户在通过发送文件控制包发送文件。如果发送接收为1，则对应于用户在通过发送文件控制包接收文件。<br>
control_type表示FILE_CONTROL的用途。control_type为0表示文件FILE_CONTROL数据包用于告诉朋友文件传输被接受，或者我们正在继续被我们暂停的文件传输。控件类型1用于通知他人暂停文件传输。<br>
如果一方暂停文件传输，则该方必须是解除暂停的那一方。如果双方都暂停文件传输，双方必须都解除暂停，然后才能恢复文件传输。例如，如果发送方暂停文件传输，则接收方不能取消暂停。要取消暂停文件传输，请使用control_type 0。文件只有在进行中并已经被接受,才能暂停。<br>
control_type 2用于终止、取消或拒绝文件传输。当接收到FILE_CONTROL时，目标文件传输被认为是停止的，将立即擦除，其文件号可以重用。发送FILE_CONTROL的peer也要擦除自己的对应的文件传输。此控件类型传输双方随时可用。<br>
control_type 3，即seek control type,用于通知文件的发送者从文件中的其他索引开始发送，而不是从0开始。它只能紧跟在接收到FILE_SENDREQUEST包之后，并且在通过发送control_type为0的FILE_CONTROL来接受文件之前使用。使用此control_type时，将在FILE_CONTROL中追加一个8字节的其他控件类型中不存在的big endian格式的额外数字。这个数字表示从文件从开始到末尾顺序的索引（以字节为单位），文件发送者应该从该索引开始发送文件。此控件类型的目标是确保可以在核心重新启动时恢复文件传输。Tox客户端可以通过文件ID知道他们是否已经接收到文件的一部分，然后使用这个包告诉另一方从最后一个接收的字节开始发送。如果seek position大于或等于文件的大小，则seek数据包无效，收到这个seek的peer将会将其作废。<br>
因此，要接受文件，tox将发送一个seek包（如果需要），然后发送一个control_type为0（accept）的FILE_CONTROL包，告诉文件发送者该文件已被接受<br>。
一旦文件传输被接受，文件发送方将从文件开始（或从文FILE_CONTROL seek包（如果收到）的位置）开始按顺序块发送文件数据。<br>
使用FILE_DATA包发送文件数据。文件编号对应于文件块所属的文件传输。文件传输接收模块假定一旦接收到的文件块数据大小不等于最大值（1371字节），文件传输就结束。当文件大小未知（设置为uint64_max）时,这就是发送方告诉接收方文件传输完成的方式。文件传输接收模块还假定，如果接收到的数据量等于在FILE_SENDREQUEST中接收到的文件大小，则文件发送已完成并已成功接收。紧随其后，文件传输接收模块立即释放文件号，以便新的传入文件传输可以使用该文件号。协议实现时应该丢弃接收到的任何大于开始时接收到的文件大小的额外数据。<br>
在文件大小为0的文件传输中，发送方将发送一个FILE_DATA包，文件数据大小为0。<br>
发送方将通过检查好友是否已收到发送的最后一个FILE_DATA包（包含文件的最后一个块）来了解接收方是否已成功接收文件。可以使用net_crypto检查通过它发送的数据包是否已被接收,通过存储发送数据包的数据包编号并稍后在net_crypto中进行验证。一旦net _crypto说对方接收到数据包，文件传输就被认为是成功的，并被擦除，文件号可以被重用来发送新的文件。<br>
FILE_DATA包的发送速度应尽可能快，因为net_crypto连接可以根据其拥塞控制对其进行处理。<br>
如果好友离线，所有文件传输都在toxcore中清除。这使得toxcore更简单，因为它没必要处理文件传输的恢复。它还使客户端更简单，因为恢复文件传输的方法保持不变，即使客户机重新启动，或者ToxCore由于互联网连接不好而失去与好友的连接。<br>
# 群聊相关包


Packet ID|	Packet Name
---|:--
0x60|	INVITE_GROUPCHAT
0x61|	ONLINE_PACKET
0x62|	DIRECT_GROUPCHAT
0x63|	MESSAGE_GROUPCHAT
0xC7|	LOSSY_GROUPCHAT

Messenger还负责保存好友列表和好友的其他信息，以便在关闭重新启动ToxCore时能保留所有好友、长期密钥和重新连接到网络所需信息。<br>
Messenger存储的重要信息包括：长期私钥、当前nospam、朋友的公钥以及用户当前发出的所有好友申请。网络DHT节点、TCP relays和一些onion节点以帮助重新连接。<br>
除此之外，还可以存储很多可选数据，如好友的用户名、自己当前的用户名、好友的状态消息、自己的状态消息等等。toxcore存储的具体数据格式将在后面解释。<br>
如果客户端已启用TCP服务器，则从ToxCore messager模块将运行该服务器。TCP服务器通常作为bootstrap节点包的一部分独立运行，但可以在客户端中启用。如果在toxcore中启用，Messenger将向TCP relay添加正在运行的TCP服务器。<br>
Messenger模块将基于公钥连接到朋友的一串代码转变为了真正的即时通讯器。<br>
# TCP 客户端
TCP 客户端是TCP服务的客户端,他建立并保持与TCP服务open的连接.<br>
所有包的格式都在TCP server中有详细解释,所以本章仅包含TCP server文档中没有的关于TCP client的特殊细节.<br>
TCP客户端可以选择通过代理连接到TCP服务器。最常见的代理类型（SOCKS、HTTP）通过使用该特定类型代理的协议的代理来建立连接。通过该代理与TCP服务器建立连接后，从应用程序的角度来看，套接字的行为与直接连接到TCP服务器实例的TCP套接字完全相同。这意味着支持代理很容易。<br>
TCP客户端首先通过代理或直接与TCP服务器建立TCP连接。当连接到TCP服务器时，它使用DHT公钥作为其长期密钥。<br>
它建立到TCP服务器的安全连接。建立到TCP服务器的连接后，当从TCP服务器接收到握手响应时，ToxCore 程序立即发送一个ping包。理想情况下，发送的第一个数据包将是路由请求数据包，但此解决方案有助于简化代码并允许服务器确认连接。<br>
与所有其他数据包一样，ping包以加密包的形式发送。<br>
Toxcore TCP客户端每30秒发送一次ping包，超时时间为10秒，与Toxcore TCP服务器ping包的间隔和超时时间相同。他们是一样的，因为他们完成了同样的事情。<br>
TCP客户端必须有一种机制来确保重要的数据包（路由请求、断开连接通知、ping数据包、ping响应数据包）不会因为TCP套接字已满而被丢弃。如果发生这种情况，TCP客户端必须保存这些数据包，并在服务器上的TCP套接字可以再次写入时按顺序优先发送它们。TCP客户端还必须考虑到数据包可能大于它当前可以写入套接字的字节数。在这种情况下，它必须保存没有写入套接字的数据包的字节，并在套接字允许的情况下尽快将它们写入套接字，这样连接就不会断开。它还必须假定它可能只接收加密数据包的一部分。如果发生这种情况，它必须保存它接收到的包的一部分，并在处理它之前等待包的其余部分到达。<br>
TCP客户端可用于向连接到TCP服务器的好友打开路由。这是通过使用朋友的DHT公钥向TCP服务器发送路由请求来完成的。这会告诉服务器注册到数据包中发送的DHT公钥的connection_id。然后，服务器将使用路由响应包进行响应。如果连接被接受，TCP客户端将存储此连接的connection_id。TCP客户端将确保此路由响应数据包是对其发送的路由数据包的响应，通过存储它向该公钥发送的路由数据包并根据它检查响应。这可以防止恶意TCP服务器利用客户端的可能性。<br>
TCP客户端将处理连接通知和断开连接通知，并通知使用它的模块与peer的连接的状态是已打开或已关闭。<br>
TCP客户端将发送一个断开连接通知来终止与好友的连接。它必须发送一个断开连接通知包，不管被通知peer是在线还是离线，以便TCP服务器注销连接。<br>
通过使用OOB（out of band）包和已连接的连接，可以通过TCP relay向好友发送数据。要发送OOB包，必须知道该朋友的DHT公钥。OOB包是以不可预测方式发送的，在发送之前，无法查询TCP relay以查看好友是否已连接。当通过TCP relay与好友的连接未处于连接状态，但已知好友已连接到该relay时，应发送OOB数据包。如果朋友是通过TCP relay连接处于连接状态时，那么应该发送正常的数据包，因为它们小于OOB包。
OOB recv和数据包必须处理并传递给使用它的模块。
# TCP连接
tcp_connections负责处理多个tcp客户端应用，以便通过tcp relays与朋友建立可靠的连接。只使用一个relay连接到一个朋友是不太可靠的，因此TCP_connections提供了管理多个中继所需的抽象层。例如，它可以确保如果一个relay中断，与peer的连接不会受到影响。这是通过使用多个relay连接到一个peer来完成的。<br>
TCP_connections高于TCP客户端，低于net_crypto。<br>
TCP_connections中的TCP连接定义为通过一个或多个TCP relays与peer的连接。要使用TCP_connections连接到另一个peer，将创建一个TCP_connections到具有DHT公钥为x的peer的连接。我们知道的peer连接到的一些TCP relay将与该peer连接。如果peer还没有直接连接，那么这些relay则是peer通过onion模块发送给我们的relay。一旦建立了连接，peer也会发送一些直接连接的relay，但是，这是由另一个模块完成的。<br>
tcp_connections有它所连接的所有relays的列表。它试图尽可能减少所连接的relay的数量，以最大限度地减少relay带来的负载，并降低客户端的带宽使用。在toxcore中，每个peer所需的TCP relay连接数设置为3，最大值设置为6。这些数字设置的原因是1表示没有备用relay，2表示只有1个备用relay。为了确保连接可靠，3似乎是一个合理的下限。最大数量6是可以绑定到每个peer的最大relay数量。 If 2 peers are connected each to the same 6+ relays and they both need to be connected to that amount of relays because of other friends this is where this maximum comes into play. 。这个数字是6是没有原因的，但是在toxcore中，它必须至少是所需数字（3）的两倍，因为代码假定这一点。<br>
如有必要，TCP_connections将连接到TCP relays，以使用它们发送洋葱包。只有在没有UDP连接的情况下才会这样做。当存在一个UDP连接时，数据包是用UDP发送的，因为用TCP relay发送数据包相比来说不太可靠。同样重要的是，我们始终连接到某些relays，因为仅使用TCP的peer通过这些relays才能初始化与我们的连接。<br>
在ToxCore中，每个客户端都连接到3个relay，即使没有TCP peers，也不需要onion。这可以优化为:只有当toxcore初始化时，才连接到这些relay，因为这是唯一peer通过我们连接到的TCP relay来连接我们的情况。由于洋葱的工作原理，初始化时，洋葱中会搜索每个peer，然后如果找到它们，则会将连接回所需的信息（DHT PK、TCP relay）发送给它们，因此初始化之后不应该有更多的peer通过TCP relay连接到我们。这可能是进一步降低TCP relay负载的一种方法，然而，在实现它之前还需要进行更多的研究。<br>
TCP_connections选择一个relay，并将仅用其向另一个peer发送数据。不为每个数据包选择随机连接的relay的原因是，它严重降低了两个peer之间的链路质量，使有损视频和音频传输的性能非常差。因此，选择一个relay并使用它发送所有数据。如果出于任何原因，无法通过该relay再发送数据，则使用下一个relay。这种情况发生的一种可能是TCP套接字已满，此时，则不必丢弃relay。只有当relay超时或变得无用时（如果relay太多或不再用于将数据relay到任何peer），才会丢弃relay。<br>
toxcore中的TCP_connections还包含使连接进入休眠状态的机制。如果在与TCP建立连接后，与peer的连接通过UDP建立，则与其他peer的TCP连接可能会进入休眠状态。UDP是net_crypto首选的与其他peer通信的方法。为了在当UDP连接失败后能追溯曾用来与其他peer连接的relay,当连接进入休眠状态时，relay由TCP_connections保存。仅由该休眠连接使用的任何relay都将被保存，然后断开。如果连接被唤醒，relay将重新连接到,并重新建立起连接。将连接置于休眠状态等价于保存连接使用的所有relay并删除连接。唤醒连接等价于创建具有相同参数的新连接和恢复所有relay。<br>
应考虑一种检测潜在的功能异常的relay的方法，这些relays未连接到peer时谎称自己连接到了,或恶意丢弃所有数据包,试图破坏网络。Toxcore目前没有实施这样的系统，添加一个系统需要更多的研究，而且可能还需要扩展本协议。<br>
当TCP连接连接到relay时，它将为该relay创建一个新的TCP客户端实例。在任何时候，如果tcp客户端实例报告它已断开连接，则将丢弃改tcp relay。一旦TCP relay报告它已连接，TCP_connections将查找与relay关联的所有连接，并向relay宣布它希望通过路由请求连接到每个连接。如果relay报告某个连接的peer处于在线状态，则连接号和relay将用于使用数据包在该连接中发送数据。如果peer没有报告为在线，但relay与连接关联，则将使用TCP OOB（out of band）数据包来发送数据，而不是普通数据包。在这种情况下，使用TCP OOB数据包是因为relay极有可能连接了peer，但它没有发送路由请求来连接到我们。<br>
TCP_connections用作各个tcp客户端实例和各个net_crypto之间的桥梁，或者用作单独的连接与需要一个接口封装使看上去像一个连接的某个东西之间的桥梁。<br>
# TCP服务器
Tox中的TCP服务器的目标是在无法直接连接的客户端之间充当TCP relay，或者由于某些原因限制只能使用TCP协议进行连接的客户端之间充当TCP中继。TCP_server通常只在实际的服务器机器上运行，但是任何tox客户端都可以托管一个，运行所需的的API通过tox.h api提供。<br>
要连接到托管的TCP服务器，ToxCore使用TCP客户端模块。<br>
ToxCore中的TCP服务器实现目前可以在Linux上的epoll上工作，也可以使用未经优化but portable socket polling。<br>
TCP客户端和服务器之间的TCP连接是加密的，以防止外部人员仅通过查看某个人与TCP服务器的连接,知道诸如谁正在连接到谁的信息。例如，当有人通过Tor之类的东西连接时，这很有用。它还防止有人在数据流中注入数据，并使之伪装为数据流，这样我们就可以假定接收到的任何数据都没有被篡改，并且正是客户端发送的数据。<br>
当客户端第一次连接到TCP服务器时，他开启一个TCP连接到TCP服务器正在侦听的IP及端口。一旦建立了连接，他就发送一个握手数据包，然后服务器用自己的数据包响应，并建立了一个安全的连接。然后，连接被称为未确认，客户端必须向服务器发送一些加密数据,服务器才会将连接标记为已确认。它这样工作的原因是为了防止一种攻击，在这种攻击中，peer会发送握手数据包，然后立即超时。为了防止这种情况发生，服务器在标记该peer为已确认之前必须等待几秒钟，等待一个信号，表明客户端收到了握手数据包。然后，两者可以使用加密连接进行通信。<br>
TCP服务器本质上只是两个peer之间的一个relay。当TCP客户端连接到服务器时，他会告诉服务器他希望服务器连接到哪个客户端。如果两个客户端都向服务器表明希望彼此连接，服务器才允许两个客户端彼此连接。这是为了防止检查是否有非好友的人连接到了TCP服务器。TCP服务器支持通过它无目的地将数据包发送给带有公钥X（OOB数据包）的客户端，但是TCP服务器不提供任何反馈，也不提供任何关于数据包是否到达的信息，因此，仅向可能不知道我们连接到当前的TCP服务器但我们确定他们连接到了这台服务器的好友才会有用。当一个peer发现另一个peer的TCP relay和DHT公钥在而另一个peer发现其DHT公钥前时，就会发生这种情况。在这种情况下，将使用OOB包，直到另一个peer知道该peer已连接到relay并通过relay建立连接。<br>
为了使toxcore在TCP上工作，只有TCP服务器支持从TCP客户端relay洋葱包，并将来自它们的任何响应发送到TCP客户端。<br>
发送如下128字节的握手数据包到服务器来建立到服务器的安全连接.<br>

Length|	Contents
---|---
32|	DHT public key of client
24|	Nonce for the encrypted data
72|	Payload (plus MAC)

Payload 使用客户端DHT私钥和服务器公钥以及nonce;

Length|	Contents
---|---
32|	Public key
24|	Base nonce

其中Base nonce是TCP客户端希望TCP服务器用来加密发送到TCP客户端的数据包。<br>
前32个字节是公钥（DHT公钥），TCP客户端用它向服务器声明自己。接下来的24个字节是一个nonce，TCP客户端将它与数据包的前32个字节中的公钥所对应的的私钥一起，用来加密此“包”的其余部分。此数据包的加密部分包含一个临时公钥，该公钥将在连接期间用于加密，之后将被丢弃。它还包含一个Base nonce，将稍后用于加密发送到TCP客户端的数据包。<br>
如果服务器成功地解密握手数据包中的加密数据，并以长度为96字节的以下握手响应进行响应：

Length|	Contents
-|-
24|	Nonce for the encrypted data
72|	Payload (plus MAC)

Payload 使用服务端DHT私钥和客户端公钥以及nonce;

Length|	Contents
-|-
32|	Public key
24|	Base nonce

其中base nonce是TCP服务器希望TCP客户端使用它来加密发送到TCP服务器的数据包。
客户端已经知道服务器的长期公钥，因此在响应中省略了它，而在未加密的部分中只存在一个nonce。响应的加密部分与请求的加密部分具有相同的元素：绑定到此连接的一个临时公钥，以及稍后解密从TCP客户端接收的数据包时将使用的base nonce,每个连接的这两个元素都是唯一的,与别的连接都不同。<br>
在toxcore中，base nonce和其他所有nonce一样随机生成，必须随机生成以防止nonce重用。例如，如果双方使用的nonce都是0，因为双方使用相同的密钥来加密彼此发送的数据包，那么两个数据包将使用相同的nonce进行加密。然后，这些数据包可能被重播回发送者，这将导致问题。在net_crypto中使用了类似的机制。<br>
在此之后，客户端将知道服务器的连接临时公钥和base nonce，服务器将知道客户端的连接临时公钥和base nonce。
然后，客户端将向服务器发送加密数据包，数据包的内容无关紧要，必须由服务器正常处理（例如：如果是ping，则发送pong响应）。第一个数据包必须是一种有效的加密数据包），唯一重要的是，该数据包由客户端正确加密，因为这意味着客户端已经正确地接收到服务器发送给它的握手响应，并且该handshake由客户端发送给服务器，而不是攻击者重放数据包。如果客户端不发送任何加密数据包，服务器必须通过超时来防止资源消耗攻击，以便服务器向服务器证明连接已正确建立。<br>
ToxCore没有客户端超时，而是将连接客户端存储在大型循环列表中，如果列表中的entry被新的连接替换，则会超时。其背后的原因是，它可以防止TCP flood攻击对当前连接的节点产生负面影响。然而，有很多更好的方法可以做到这一点，而Toxcore这样做的唯一原因是因为写起来非常简单。确认连接后，它们将移动到其他地方。<br>
当服务器确认连接时，它必须查看已连接的peer列表，以查看它是否已使用相同的已公布公钥连接到客户端。如果是这种情况，服务器必须终止以前的连接，因为这意味着客户端以前超时并正在重新连接。由于toxcore的设计，两个合法的不同的peer不太可能拥有相同的公钥，因此这是正确的行为。
加密的数据包对此连接外的人来说是这样的：

Length	|Contents
-|-
2	|uint16_t length of data
variable|	encrypted data

在TCP流中，它们看起来像：[[length][data]][[length][data]][[length][data]]....<br>
客户端和服务器都使用以下（临时连接公/私（客户端和服务器）连接密钥），这些密钥分别为连接生成，然后在握手中发送给另一方。然后像下一个图表所示那样使用它们来生成一个两边都相等的共享密钥。<br>
生成的共享密钥双方相等，用于加密和解密被加密的数据包。<br>
发送到客户端的每个加密数据包都将使用共享密钥和一个nonce进行加密，其中nonce具体为：（客户端base nonce+发送的数据包序号，因此对于第一个数据包，它是（从0开始）nonce+0，第二个是nonce+1，依此类推。注:nonce和toxcore中通过网络发送的所有其他数字一样，都是big-endian格式的数字，因此当它们增加1时，最不重要的字节是最后一个字节）<br>
从客户端接收到的每个数据包都将使用共享密钥和一个nonce解密，其中nonce具体为：（服务器base nonce+发送的数据包序号，因此对于第一个数据包，它是（从0开始）nonce+0，第二个是nonce+1，依此类推。注意，nonce和toxcore中通过网络发送的所有其他数字一样，都是big-endian格式的数字，因此当它们增加1时，最不重要的字节是最后一个字节）<br>
加密的数据包在toxcore tcp服务器协议实现中的最大容量为2+2048字节，2048字节足够大，以确保所有toxcore数据包都可以通过并留下一些额外的空间，以防将来需要更改协议。2字节表示数据长度的大小，2048字节表示加密部分的最大大小。这意味着最大大小是2050字节。在当前的ToxCore中，发送的最大加密数据包的大小为2+1417，共1419个。<br>
握手格式背后的逻辑是：
1. 需要向服务器证明我们拥有与我们自己宣布的公钥相关的私钥。
2. 需要建立一个具有完全前向保密性的安全连接
3. 防止任何replay、impersonation或其他攻击<br>

它如何实现这些关键点：
1. 如果客户端没有与公钥相关的私钥，他们将无法创建握手数据包。
2. 客户端和服务器生成的在握手数据包的加密部分的临时会话密钥用于在会话期间加密/解密数据包。
3. 以下攻击做了防御：
* 攻击者修改握手数据包的任何字节：解密失败，没有可能的攻击。
* 攻击者从客户端捕获握手数据包并稍后将其replays到服务器：攻击者将永远无法让服务器确认连接（无效）。
* 攻击者捕获服务器响应并在客户端下次尝试连接到服务器时将其发送到客户端：客户端永远不会确认连接。（请参阅：TCP_client）
* 攻击者试图模拟服务器：他们无法解密握手数据包，也无法响应。
* 攻击者试图模拟客户端：服务器将无法解密握手数据包。

加密数据包格式背后的逻辑是：
1. TCP是一个流协议，我们需要数据包。
2. 必须防止任何攻击

它如何完成这些要点：
1. 每个加密数据包前2个字节表示长度。我们假设一个正常工作的TCP将按顺序传递字节，从而使其工作。如果TCP不这样做，则很可能意味着它正受到攻击，此时请看下一点。
2. 防止以下攻击：
* 修改长度字节将使连接超时或解密失败。
* 修改任何加密的字节将导致解密失败。
* 注入任何字节都将导致解密失败。
* 尝试重新排序数据包将导致解密失败，因为有表示顺序的nonce。
* 从流中删除任何数据包都将导致解密失败，因为有表示顺序的nonce。

# 加密payload类型
以下是可在加密数据包中传输的各种数据类型.<br>
Routing request (0x00)

Length|	Contents
-|-
1	|uint8_t (0x00)
32	|Public key

Routing request response (0x01)

Length|	Contents
-|-
1|	uint8_t (0x01)
1|	uint8_t rpid
32|	Public key

如果被拒绝rpid为无效connection_id(0),如果被接受则rpid为connection_id.
Connect notification (0x02)

Length|	Contents
-|-
1|	uint8_t (0x02)
1|	uint8_t connection_id of connection that got connected

Disconnect notification (0x03)

Length|	Contents
-|-
1|	uint8_t (0x03)
1|	uint8_t connection_id of connection that got disconnected

Ping packet (0x04)

Length|	Contents
-|-
1|	uint8_t (0x04)
8|	uint64_t ping_id (0 is invalid)

Ping response (pong) (0x05)

Length|	Contents
-|-
1	|uint8_t (0x05)
8|	uint64_t ping_id (0 is invalid)

OOB send (0x06)

Length|	Contents
-|-
1|	uint8_t (0x06)
32|	Destination public key
variable|	Data

OOB recv (0x07)

Length|	Contents
-|-
1|	uint8_t (0x07)
32|	Sender public key
variable|	Data

Onion packet (0x08)<br>
和初始onion包格式一样,但包id是0x08而不是0x80.<br>
Onion packet response (0x09)<br>
和onion包格式一样,但包id是0x09而不是0x8e.<br>
Data (0x10 and up)

Length|	Contents
-|-
1	|uint8_t packet id
1	|uint8_t connection id
variable|	data

在两个Tox peer之间可能会有多个数据包传输,TCP服务器的设置方式是,在relay时尽量减少浪费，因此在relay上客户端必须创建到另一个客户端的连接。连接号是一个uint8_t，必须等于或大于16才能有效。由于uint8_t的最大值为256，这意味着每个连接可以拥有的与其他客户端的不同连接的最大数量为240。有效connection_id大于16的原因是它们是数据包的第一个字节。目前只用0到9，但我们保留了一些额外的，以防我们需要扩展协议而不完全重构它。<br>
路由请求（由客户端发送到服务器）：将路由请求发送到要用公钥连接到的peer的服务器，其中公钥是peer标识自己的公共密钥。服务器必须用路由响应对此进行响应。<br>
路由响应（由服务器发送到客户端）：对路由请求的响应，告诉客户端路由请求是否成功（有效connection_id），如果成功，告诉他们连接的ID（connection_id）。路由请求中发送的公钥也在响应中发送，这样客户端就可以同时向服务器发送多个请求，而无需使用代码来跟踪哪个响应属于哪个公钥。<br>
路由请求失败的唯一原因是连接已达到最大同时连接数。如果路由请求失败，响应中的公钥将是失败请求中的公钥。<br>
连接通知（由服务器发送到客户端）：告诉客户端connection_id现在已连接，表示另一方处于再详状态，可以使用此connection_id发送数据。<br>
断开连接通知（由客户端发送到服务器）：当客户端希望服务器忘记与通知中的connection_id相关的连接时发送。服务器必须移除此连接，并且必须能够为另一个连接重新使用连接ID。如果连接已连接，服务器必须向另一个客户端发送断开连接通知。另一个客户机必须认为该客户机只是与TCP服务器断开了连接。<br>
断开连接通知（由服务器发送给客端）：由服务器发送给客户端，告诉他们已连接的具有connection_id的连接现在已断开。当连接中的另一方客户端断开连接时，或者当他们告诉服务器终止连接时（见上文），就会发送该消息。<br>
ping和pong数据包（可以由客户端和服务器发送，两者都将响应）：ping数据包用于知道连接的另一端是否仍然活动。TCP建立后没有任何健全的超时（1周不健全），因此我们必须有自己的方式来检查另一方是否仍然活动。Ping ID可以是除0以外的任何内容，这是因为ToxCore收到pong响应后,设置变量存储发送给0的ping_ID时的方式，意味着0无效。<br>
服务器应该每X秒发送一次ping包（Toxcore TCP_server每30秒发送一次，如果10秒内没有响应，则会超时）。服务器应该立即用pong包响应ping包。<br>
服务器应该使用与ping包中的ping-id相同的pong包响应ping包。服务器应该检查每个pong包是否包含与ping中相同的ping-id，如果不是，则必须忽略pong包。<br>
OOB发送（由客户端发送到服务器）：如果连接了一个私钥等于其宣布使用的密钥的peer，则OOB发送数据包中的数据将作为OOB recv数据包发送给该peer。如果没有连接这样的peer，则丢弃数据包。toxcore tcp_server协议实现中最大OOB数据长度为1024。选择1024是因为它对于与握手相关的net_crypto数据包足够大，并且足够大，能够保证对协议的任何更改都不需要破坏TCP服务器。但是，对于通过已建立的net_crypto连接发送的最大的net_crypto数据包来说，它还不够大，无法阻止通过OOB数据包发送这些数据包。<br>
OOB recv（由服务器发送到客户端）：OOB recv使用发送OOB发送包的peer的公钥和确切数据发送。<br>
OOB数据包可以像普通的数据包一样使用，但是额外的大小使得仅通过它们发送数据的效率低于使用数据包。<br>
数据：只有当相应的connection_id为“连接”（已收到来自它的连接通知）时，才能发送和接收数据包。如果服务器接收到不连接或已存在的连接的数据包，它将丢弃该数据包。<br>
为什么我们对所有数据包使用不同的数据包ID，而有些数据包只由客户端发送，有些数据包只由服务器发送？原因是这样就不那么容易混淆了。
# 好友连接
friend_connection是位于DHT、洋葱和net_crypto模块顶部的模块，负责将三者连接在一起。<br>
好友连接中的好友由其真正的公钥表示。在friend_connection中添加好友时，将为该好友创建一个onion搜索entry。这意味着洋葱模块将开始寻找这个好友，并将他们的DHT公钥发送给那个好友，并且TCP relay它所连接的，以防只有TCP才能连接到。<br>
一旦洋葱返回peer的DHT公钥，DHT公钥就会被保存，添加到DHT好友列表中，并创建新的net_crypto连接。onion为这个好友返回的任何TCP relays都被传到这个net_crypto连接。<br>
如果DHT与好友直接建立的UDP连接，那么friend_connection会将好友的IP/port传到net_crypto，并保存它，以便在断开连接时用于重新连接到朋友。<br>
如果net_crypto发现好友拥有一个不同的DHT公钥（如果好友重新启动客户端，则可能发生这种情况），则net_crypto会将新的DHT公钥传到onion模块，并删除旧的DHT公钥的DHT entry并将其替换为新的。当前的net_crypto连接也将被终止，并将创建一个新的具有正确DHT公钥的连接。<br>
当好友的net_crypto连接上线时，friend_connection会告诉onion模块好友在线，这样它就可以停止花费资源寻找好友。当好友连接下线时，friend_connection将告诉onion模块，以便它可以再次开启好友查找。<br>
通过net_crypto连接发送给好友的数据包中在friend_connection层面处理的有两种类型，Alive数据包和TCP relay数据包。Alive数据包是数据包ID或数据的第一个字节（此数据包中仅有的字节）为16的数据包。它们用于检查另一个朋友是否仍在线。net_crypto在建立连接时没有任何超时，因此使用此数据包来捕获超时。在Toxcore中，此数据包每8秒发送一次。如果在32秒内没有收到这些数据包，则连接将超时并终止。这些时间数值设定似乎造成的问题最少，32秒也不会太长，这样，如果一个朋友超时，Toxcore不会很长时间内都错误的把他们看作在线状态。通常，当一个朋友离线时，他们有时间在net_crypto连接中发送一个断开连接的数据包，这使得他们即时离线。<br>
在ToxCore中,当旧的网络加密连接超时时，停止通过创建新的net_crypto连接来连接到好友的超时设置与DHT peer的超时相同（122秒）。但是，它是根据上次收到好友的DHT公钥或好友的net_crypto连接上线后下线的时间计算的。用最近的时间来计算超时。在超时之前，将重新创建net_crypto连接（如果连接失败）。<br>
在ToxCore中，每隔5分钟，Friend_Connection会向每个已连接的好友发送3个relays列表（与TCP_Connections中的目标TCP relay连接数相同）。在发送relay之前，它们与当前的net_crypto->TCP_connections连接相关联。这有助于使用relays将两个好友连接在一起，因为接收数据包的好友会将发送的relays关联到他们接收到的net_crypto连接。当双方都这样做时，他们将能够使用relays相互连接。共享relay包的包ID或包的第一个字节是0x11。接下来是一些以packed node格式存储的TCP relays。

Length|	Contents
-|-
1	|uint8_t (0x11)

如果本地IP作为数据包的一部分接收，则本地IP将替换为发送relay的peer的IP。这是因为我们假设这是尝试连接到TCP relay的最佳方式。如果发送relay的peer使用本地IP，则应使用发送的本地IP来连接到relay。<br>
对于所有其他的数据包，通过friend_Connection传递到顶层messenger模块。它还将有损和无损数据包从net_crypto中分离出来。<br>
friend connection负责建立与好友的连接，并为上层messenger层提供一个简单的交互界面，用于接收和发送消息、添加和删除好友，以及了解好友是否已连接（在线）或未连接（离线）。
# 好友申请
作为洋葱数据包发送时的好友申请数据包：<br>
作为net_crypto数据包发送时的好友申请数据包（如果我们由于群聊而直接连接到peer，但不是他们的好友）：<br>
当一个好友被添加到toxcore中并带有他们的tox id和消息时，这个朋友被添加到friend_connection中，然后toxcore尝试发送好友申请。<br>
发送朋友请求时，Toxcore将检查发送朋友请求的peer是否已使用net_crypto连接进行连接，如果这两者都在同一组聊天中，则可能发生这种情况。如果是这种情况，那么好友请求将作为net_crypto包使用该连接的发送。否则，它将以onion数据包发送。<br>
Onion数据包包含发送方的真实公钥，如果建立了net_crypto连接，则意味着peer知道我们的真实公钥。这就是为什么好友请求不需要包含peer的真正公钥的原因。<br>
在toxcore中，朋友请求以2秒、4秒、8秒...指数级递增的间隔发送。这样好友请求会被重新发送，但最终被重新发送的间隔是太大，他们基本上等于超时了。发送方无法知道peer是否拒绝好友请求，这就是为什么好友请求需要以某种方式超时的原因。请注意，间隔是最短的超时时间，如果ToxCore无法发送该好友请求，它将重试，直到成功发送。不能发送朋友请求的一个原因是onion没有在onion中找到好友，因此不能向他们发送onion数据包。<br>
接收到的好友请求被传给客户端，客户端将向用户显示好友请求的消息，并询问用户是否要接受好友请求。通过添加发送好友请求的peer为好友接受朋友请求，通过忽略它来拒绝。<br>
朋友请求被多次发送，这意味着为了防止同一个朋友请求被多次发送到客户端，ToxCore会保留一个它从一个真正的公钥接收到的最后一个真正的公钥列表，并丢弃从一个真正的公钥接收到的但已在那个名单上任何朋友请求。在toxcore中，这个列表是一个简单的循环列表。有很多方法可以改进和提高效率，因为循环列表不是很高效，但目前它在Toxcore中的使用体验很好。<br>
来自已添加到朋友列表的公钥的朋友请求也应被丢弃。<br>
# 群聊
未完待续......