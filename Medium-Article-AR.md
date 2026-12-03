# CCNA Lab 01 | بناء شبكة محلية وتأمينها باستخدام Cisco Packet Tracer

بدأت تطبيق ما تعلمته في CCNA بشكل عملي باستخدام Cisco Packet Tracer. في هذا المختبر كان هدفي بناء شبكة محلية بسيطة لأربعة أجهزة، ثم تطبيق بعض الإعدادات الأمنية والإدارية على الـ Switch والتأكد من أن الاتصال بين الأجهزة ما زال يعمل بعد التعديلات.

## 1. تصميم الشبكة (Network Topology)

استخدمت Switch من نوع Cisco 2960-24TT وأربعة أجهزة PC، وربطت الأجهزة به باستخدام كابلات Copper Straight-Through. اخترت Star Topology لأنها بسيطة وتسهل إضافة الأجهزة وتحديد مكان المشكلة عند حدوث عطل في أحد الكابلات أو المنافذ.

![تصميم الشبكة](images/01-star-topology.png)

وزعت عناوين IP على الأجهزة بالشكل التالي:

| الجهاز | IP Address | Switch Port |
|---|---|---|
| PC0 / EMP-01 | 192.168.1.10 | Fa0/1 |
| PC1 / EMP-02 | 192.168.1.11 | Fa0/2 |
| PC2 / EMP-03 | 192.168.1.12 | Fa0/3 |
| PC3 / EMP-04 | 192.168.1.13 | Fa0/4 |

جميع الأجهزة ضمن الشبكة 192.168.1.0/24، ولا نحتاج إلى Router أو Default Gateway في هذا المختبر لأن الاتصال محلي فقط.

![الشبكة داخل Packet Tracer](images/02-packet-tracer-topology.png)

## 2. إعداد الـ Switch وحماية الوصول إليه

بدأت بتغيير اسم الـ Switch إلى SW-ACCESS-01 حتى يكون من السهل تمييزه عند إدارة شبكة تحتوي على عدة أجهزة. بعدها أوقفت DNS Lookup لتجنب تأخير سطر الأوامر عند كتابة أمر غير صحيح.

```text
enable
configure terminal
hostname SW-ACCESS-01
no ip domain-lookup
enable secret <ENABLE_SECRET>
service password-encryption
banner motd #Authorized access only. Unauthorized access is prohibited.#
line console 0
password <CONSOLE_PASSWORD>
login
exec-timeout 5 0
logging synchronous
exit
```

استخدمت enable secret لحماية وضع الإدارة المتقدم، ووضعت كلمة مرور لاتصال Console مع تفعيل login. كذلك حددت مدة خمس دقائق لإنهاء الجلسة عند عدم استخدامها، وأضفت رسالة تحذير عند الوصول إلى الجهاز. أما logging synchronous فيساعد على عدم مقاطعة كتابة الأوامر برسائل النظام.

الأمر service password-encryption يخفي بعض كلمات المرور النصية في الإعدادات، لكنه في هذا الإصدار يستخدم Type 7 لكلمة مرور Console، وهي صيغة ضعيفة وقابلة للعكس. لذلك لا أعتبرها حماية كافية في بيئة حقيقية.

![الإعدادات الأولية وحماية الوصول](images/03-basic-configuration.png)

## 3. تنظيم المنافذ وإغلاق غير المستخدم منها

أضفت وصفًا لكل منفذ مستخدم باسم الموظف المقابل له. مثلًا:

```text
interface fastEthernet 0/1
description EMP-01
exit
```

كررت ذلك للمنافذ Fa0/2 إلى Fa0/4. بهذه الطريقة أستطيع معرفة الجهاز الذي يتصل بكل منفذ من خلال الـ CLI بدلًا من تتبع الكابلات.

بعدها أغلقت المنافذ غير المستخدمة حتى لا يتمكن أي شخص من توصيل جهاز بمنفذ مفتوح دون إذن.

```text
interface range fastEthernet 0/5 - 24
description UNUSED-PORT
shutdown
exit
interface range gigabitEthernet 0/1 - 2
description UNUSED-UPLINK
shutdown
exit
end
```

الأمر interface range يسمح بتطبيق الإعداد نفسه على عدة منافذ، وshutdown يغلقها إداريًا. تركت منافذ الأجهزة الأربعة تعمل وأغلقت 22 منفذًا غير مستخدم، بما فيها منفذا GigabitEthernet.

![رسائل إغلاق المنافذ](images/04-unused-ports.png)

## 4. التحقق من إعدادات الشبكة

استخدمت ثلاثة أوامر لمراجعة الإعدادات:

```text
show interfaces status
show ip interface brief
show running-config
```

من خلال الأمر الأول تأكدت أن Fa0/1 إلى Fa0/4 في حالة connected وأن بقية المنافذ في حالة disabled.

![حالة المنافذ](images/05-interface-status.png)

أما الأمر الثاني فأظهر أن المنافذ الأربعة تعمل بحالة up/up، وبقية المنافذ مغلقة إداريًا. ظهور unassigned طبيعي لأن منافذ الـ Switch تعمل في Layer 2 ولا تحتاج إلى عناوين IP لتمرير الإطارات. كذلك كانت واجهة الإدارة Vlan1 مغلقة، وهذا لا يمنع التبديل داخل VLAN 1.

![حالة الواجهات وعناوين IP](images/06-ip-interface-brief.png)

راجعت أيضًا running-config للتأكد من اسم الجهاز، ووصف المنافذ، وإعدادات الحماية.

![مراجعة الإعدادات الحالية](images/07-running-config.png)

![إعدادات Console والمنافذ المغلقة](images/08-console-config.png)

## 5. اختبار الاتصال (Connectivity Test)

بعد تطبيق الإعدادات نفذت أوامر Ping من PC0 إلى الأجهزة الثلاثة الأخرى:

```text
ping 192.168.1.11
ping 192.168.1.12
ping 192.168.1.13
```

نجحت الاختبارات الثلاثة. تم إرسال واستقبال 12 حزمة اختبار دون فقدان أي منها (0% packet loss). هذا أكد أن التعديلات لم تمنع الاتصال المطلوب بين الأجهزة التي اختبرتها.

![نتائج Ping](images/09-ping-results.png)

## 6. مراجعة جدول MAC Address

```text
show mac address-table
```

في البداية كان الجدول الظاهر فارغًا، وبعد توليد حركة مرور ظهر فيه أربعة عناوين MAC من النوع DYNAMIC، كل عنوان مرتبط بمنفذ من المنافذ الأربعة المستخدمة. يتعلم الـ Switch عنوان MAC المصدر من الإطارات التي يستقبلها ويستخدم الجدول لتحديد منفذ الإرسال عند معرفة عنوان الوجهة.

![جدول MAC Address](images/10-mac-address-table.png)

## 7. حفظ الإعدادات

في النهاية حفظت إعدادات الـ Switch باستخدام:

```text
copy running-config startup-config
show startup-config
```

ظهر [OK] بعد عملية الحفظ، ثم راجعت الإعدادات المحفوظة للتأكد من وجود التعديلات. بهذه الطريقة لن تضيع الإعدادات عند إعادة تشغيل الـ Switch.

![حفظ الإعدادات](images/11-save-configuration.png)

## ماذا تعلمت من هذا المختبر؟

تعلمت أن بناء الشبكة لا ينتهي بمجرد نجاح الـ Ping. تنظيم أسماء الأجهزة والمنافذ، وإغلاق المنافذ غير المستخدمة، وحماية الوصول الإداري، والتحقق من الإعدادات وحفظها كلها خطوات مهمة تسهل إدارة الشبكة وصيانتها.

هذا المختبر بداية بسيطة، وليس اختبارًا أمنيًا شاملًا أو اختبار أداء حقيقيًا. في المختبرات القادمة سأنتقل إلى ربط الشبكات باستخدام Router، ثم تقسيمها باستخدام VLANs وتطبيق المزيد من إعدادات الحماية مثل Port Security وSSH.
