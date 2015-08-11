The Simple Item Wizard is designed for new and old users alike. New users can get started with their first items in a friendly and simplified User Interface. Past users can produce simple, one action, items in a quicker more streamlined manner. These items are fully editable using the normal interface to facilitate upgrading and alterations.
<br>

## Tutorial Videos
{|
|Simple Item Wizard: Screen Effect
{{#ev:youtube|AHvnhiFmOBc}}   
|Simple Item Wizard: Buff
{{#ev:youtube|J1J3qnvP3P0}}
|}

More coming soon."
"Give_an_item_a_duration","20121008154119","The following guide describes how you can create an advanced item with a duration. The item is automatically consumed when the duration runs out.

Start out with the advanced item you want to give a duration, or convert a simple item into an advanced.

'''Note:''' This guide requires GHI v.2.0.8 or newer

{|
|'''Step 1 - The duration'''

Add a new attribute to the item with the name 'duration' and the type 'number'. Let the default value be the duration you would like to have (in seconds).
|[[File:Duration demo1.png|left|thumb|Attribute to add]]
|-
|'''Step 2 - Display the duration'''

Add a new tooltip and give it the name 'duration'. In the dynamic action area (the big red arrow) add add a new action 'Convert number to time string' (found in the the 'string' category. As the number input, press 'att' and choose the 'duration' attribute. Press Ok to close the dynamic action. 
Add a second attribute by clicking on the output port of the first action (the squared slot). Let that action be a 'Set Tooltip Line' action. Let Text1 be 'Duration: ' (or whatever other text you want), let Text2 be the duration attribute (by pressing 'att' and choosing 'duration' on the list) and let Text3 be blank.
|[[File:Duration demo2.png|left|thumb|Tooltip and Set Tooltip Line action]]
|-
|'''Step 3 - Make the duration decrease'''
The duration value should be 1 smaller for each passing second. In order to do this, you can add a new Update Sequence (on the last page of the page of the advanced item menu). Let this update sequence have a frequency of 1 second. In the dynamic action area (again at the red arrow) add the following attributes:
* A 'GetAttribute' action. In the input (choose the attribute), press the 'att' button and choose the duration attribute. In the output choose 'var' and write the variable name 'dur'
* A 'Script' (found inside the 'Other' category). Let the script value be the script 'dur = dur - 1;'
* As the 3rd action in the chain, add a 'Lua statement' (found in the 'Other' category). Let the 'Lua statement' input have the value 'dur > 0'. Ignore the output. This action triggers its 'Is true' port when there is still duration left of the item and triggers the 'Is false' port when the duration have run out.
* At the top port (the 'Is true' port) add a 'Set attribute - number' attribute (found inside the 'Attributes' category). Choose 'var' as input and write 'dur' as output press 'att' and choose 'duration'.
* At the lower port of the Lua statement add a 'Change stack size' action. Let the value be negatively the stack size of your item. E.g. -20.
|[[File:Duration demo3.png|left|thumb|'Get attribute' action]]
[[File:Duration demo4.png|left|thumb|Final look of the update sequence]]
|}

The item is now done and should start counting down with duration. It is advised to have some item that produces this item, because it disappears from your bag.


## Item Example Code
Import code for an item with a duration of 5 minutes.
>
`_`ef[ha|34|@Y:|7]|C^|7a[Z^O&itI|BN|7|3|4$T|SY|7|3\$g"sgtqlKn%v""cv+5q|7|3t<!7#,0&(3-t9=@@K,|7|3/a3|7VII?IGBK^i|4lAdXX\_5[T^mN|7|3Qtgg]ge`i!]|7|3`(uivo-i|71_$U$"x&9Dt<$&5&6.6;188H)|7L$9;FOEEILTCNWQPHGHGUIIa^PNXf`USjYeW`o^ir[ec^gbb-"-|40|43c+zz#&Q##$wv-#**0;w|7|3|4M"E28>@.<25DO0|7|3|4a|4d9\CPOPISZdE|7hitIlWf[WqR|7u1-.>6D5E`43HH<:A+6f|<k|734?o|Wt|7%!-5(K C(<=<4.BB4CN/|7|32d6|7|39\MFTJI7[SMfG|7j\^^VozOrdXe^wX|7 cuscwmtt)4d,x qwu.Ruvy-.9u|7=.;g8*3:EP%H0240E=F)5AK<U6|7jhif;^CWX9_WMfG|7j\d]SWeq!|4$|4'Wzcciucepj(d|7;7g|Vl|74|8hf\deyckiw#bptus!kk!rwpNY.|L3|7ea6YRNCAUG6IV[LVLO^iJ|7|3M$Q|7|3Twnansdndg%a|7|3d,  $'X#w&5q|7|3t<//73(&:,E&|7|3)L>2?8Q2|7U(H0LA?SE^i>aIKZK[S[`V]]mN|7qI^`ktjjnqyhs!vumlmlznn+(us"0*zx4/+ y2$;4'49*4*-D3>G?C=YNY|4\|4_4WKKOR"OOPHGYOVV\gH|7|3KnaaieZXl^wX|7|3[#kqwyguknQ%uq0l|74KGHXP^O_zNM`OXX[EP%H5;AC1?58$DHKzNC?Y:|7]TGWYUcn|4q|4tIlQgS\`VXc]Iimpp \|7|3_6c|7+yy&"rp)v4?|4Br:'2p1&$8*t,9>/9/2K,|7FEI:]2UBHNP>LBET_@|7|3CuG|7|3JmZ`ciiitU|7|3X `tu$`|7|3c+syr!0l|74w.,w0&--=Hx@8>6,E&|7I.BCB:4HH:S^|4a|4d9|=>|7plAdO^SOiJ|7m)%&6.<-=X,+>-669#.^&fi qxxR&vr1m|75u./v$#3=Hx@448;f88910B8??EwBR3|7|36YPCSUQ_@|7|3CfSY_aO]SV9h]YsT|7wnaq +[#rrvyM!qm,h|70##+'wu. 9D|4G|4JzB66:=h::;32D:AAG$KKU6|7|39\OOUHXZVdE|7|3HkX^dfTbX[>mb^xY|7!845E=K<Lg;:M<Q>B2=m5))-0_3($>z|7B9,<>:HS|4V|4Y.QDKKHNNNY:|7|3=`EYZFW^^hI|7|3Lo\b[etU|7x`rp!,\$w"uk)e|7-'n%xqs#x6A|4D|4G|4JzR#|7|3&I6<?EEEP1|7|34|U9|7|3<_LRKUdE|7hPb`j|7mWigq$s*5x(X syqg%a|7) "k$up0;|4>|4Aq|=v|7MIyA,;0,F'|7Ja]^nfteu5dcvezgk[f;^CFXNUU/^SOiJ|7mdUe]ejV(*w'WznnruErrskj!ryy$V!1m|7|3p8/"240>z|7|3"E28>@.<25sG<8R3|7Vmijzr%q&Apo'qzz"grGj^^be9h]YsT|7wjjpcsuq$/|42|45e-!!%(S%%&yx/%,,2j66@!|7|3$G::@3CEAO0|7|33VCIOQ?MCF)XMIcD|7g#z 0(6'7R&%:/.2@x(X oosvJynj)e|7-$r')%3>|4A|4Dt</663999D%|7|3|4V|4Y.b2|7|35XEKNTTT_@|7|3CfV`MjK|7|3Nq^d]gvW|7zbtr!@#4'2b*"( q/k|73*,u.$z:E|4H|4K |=%|7WS(K6E:6P1|7Tkghxp#o$?nm'wvz-epEhMPbX__9h]YsT|7wgq^]/1#.^&uuy!Lyyzrq(y%%+](8t|7|3w?6)9;7E&|7|3)L9?EG5C9<zNC?Y:|7]tpq&y,x-Hwv.x2z#nyNqeeil@od`z[|7#qqwjz!x+6|49|4<l4((,/Z,,-%$6,339q==G(|7|3+N;FHGK<U6|7|39\IOUWESIL/^SOiJ|7m)%&6.<-=X,+@54@1#.^&uuy!P$tp/k|73*x-/+9D|4Gw?,7+'3;.G(|7|3+N;AGI7E;>!PEA[<|7_vrs( .z/Jyx2'&2$p PsggknBqfb!]|7%wjz!x+6|49|4<l4'..+111<x|7|3 C=)5?0I*|7|3-P=C<FU6|7YZe:]U[SIbC|7f`L^VOQ\Voz|4"|4%|4(X2\|7|3_'oux###.j|7|3m5u./9u|7|3x@-3,6E&|7I1CAMX-PHNF<U6|7YS?QIBDOIbm|4p|4sH|=M|7$ Ps^mb^xY|7!845E=K<Lg;:ODCO@2=m5ux/%,,a5*&@!|7D)=>*:B;15COZ/RFFJMxJJKCBTJQQW.TdE|7|3HkbUegcqR|7|3UxekqsaoehKzok*f|7.EABRJXIYtHG\QPTb?JzB66:=l@51K,|7O<GIHL=Va|4d|4g<_SSWZ*WWXPOaW^^dAhhrS|7|3|4)Y!ovvsyyy)e|7|3h0p)*q'..8t|7|3w?,2+5D%|7H0B@0D:AAQ\1TLRJ@Y:|7]BVWVNH\\Ngr|4u|4x|4 P+T|7|3Wzgmpvvv&b|7|3e|Jj|7|3m5"(!+:v|7INJzB:@8.G(|7KBD2F<7R]|4`|4c8|==|7ok@cN]RNhI|7l($%5-;,<W+*?43?1"-]%ehzpwwQ%uq0l|74+-vy'wIK=Hx@448;f88910B8??EwBR3|7|36YPCSUQ_@|7|3CfSY_aO]SV9h]YsT|7w3/0@8F7Gb65J?>BP-8h0$$(+Z.#z9u|7=*5)%19,EP|4S|4V+NBBFItFFG?>PFMMS0WWaB|7|3|4sHk^eebhhhsT|7|3|4*|4-|40|43c+p"q#(t#t05q|7HD|4G|4JzB';<;3-AA3#?@>G=E"@F>MX9|7|3<n@|7|3CfY]PR`lM|7&)!Qtk^kpakad"^|7|3a)xx!$U t#2n|7|3|4Dt<0047b445-,>4;;AL-|7|30SFFMIJHQGOUQFDXJcD|7|3GjW]ceSaWZ=la]wX|7 734D<J;Kf:9NCO>D1<l4!'-/x+!$k047f:/+E&|7I@3CEAOZ|4]|4`5X=S?HLBDOI5UY\\gH|7|3K"O|7reelhigpfntpecwi'2|45e-u%c$tr+xgz,1","%>z|798<-P%H5;AC1?58GR3|7|36h:|7|3=`MSV\\\gH|7|3Kn`haW[iuV|7|3Y!iohr&b|7*m$"m&w##3>n6.4,";w|7?$8980*>>0IT|4W|4Z/|=4|7fb7ZETIE_@|7czvw,$2#3N"!6+7&,t$Tw\_qgnnHwlh'c|7+#zk&w!u3>n6**.1\../'&8.55;m8H)|7|3,OF9IKGU6|7|39\IOUWESIL/^SOiJ|7mdWgq!QthhloCrgc"^|7&tt wxv$u"($tr+x6A|4D|4Gw?337:e7780/A7>>D!HHR3|7|36YLLREUWSaB|7|3EhU[acQ_UX;j_[uV|7y512B:H9Id87LAM<C/:j2&&*-\0%!;w|7?6)9;7EP|4S|4V+NAHHEKKKV7|7|3:]UKPIbC|7|3FiV\U_nO|7rj`e^w'Wzrxpf$`|7("i slnys1<|4?|4B|4EuMy|7|3!D17:@@@K,|7|3/RJ<PMgX9|7|3<_LRKUdE|7h`V[TmxMphnf\uV|7ys_qibdoi'2|45e|;j|7|3m5"(!+:v|7>a86&:077_FIT)LDJB8Q2|7ULN<PFA\g|4j?bZL`]xhI|7|3Lo\b[etU|7xy)Y!tzrh&b|7*!#l%vq1<|4?|4Br|=w|7PJzB-<1-G(|7Kb^_ogufv6edynzip\g<_DGYOVV0_TPjK|7n[VccU'-v&VymmqtDqqrji qxx#U 0l|7|3o7.!13/=y|7|3!D17=?-;14rF;7Q2|7Ulhiyq$p%@on(x)syfqFi]]ad8g\XrS|7viiobrtp#.|41|44d,  $'R$$%xw.$++1i55? |7|3|4Q&I<CC@FFFQ2|7|3|4c|4f|4i|4lAdVJWPiJ|7mUgeUi_ffv&Vy^jhgo$`|7(smo#-8|4;|4>n|Os|7;<Gw|=!|7TVP%H5A3<$JB8Q2|7d`5|F:|7|3=`%IJVV;O\:N[TmN|7q<>@u%U|YZ|7tswh0`(JL+g|7>:j2Rvw((h!.] 4"? |7CTQTSVIT)L3@A?8DMEU6|7hd9|=>|7qrm|4pEh_aOR[@dWYgsT|7wg]pr!,\|Ia|7)Xrv%$/:j|Mo|778Cs;-!.'@!|7Dg><,@6==Kp7@CR]2U:OODLP-ANG`A|7d8RV`_juJ|QO|7&"R|KW|7c_ksf.^&nzluLyx!ys,y*05q|79y"5!/%((BM"E*??4<@qE:6P1|7TcQegohijklmqr'z-y.gr|4uJ|JO|7&"RuB>xY|7!845E=K<Lg;:OOCAH2=m5xz+!+"(.(f7)29D%|7|3|4V+|H0|7ST_4WMA>JL]>|7a&XNMW^f0Ne]mx|4`
