Mit Feature-Codes können Sie am Telefon Befehle an die Telefonanlage absetzen. Die in Gemeinschaft benutzen Features-Codes lehnen sich an die GSM Feature-Codes an:

```
^%*0%*$: f_li
^%*0%*(%d+)#*$: f_li_%1
^%*0%*(%d+)%*(%d+)#*$: f_lir_%1_%2
^%*30#$: f_clipon
^#30#$: f_clipoff
^%*31#(%d+)$: f_dcliroff_%1
^#31#(%d+)$: f_dcliron_%1
^%*43#$: f_cwaon
^#43#$: f_cwaoff
^#002#$: f_cfoff
^##002#$: f_cfdel
^%*21#$: f_cfu
^%*21%*(%d+)#$: f_cfu_%1
^%*%*21%*(%d+)#$: f_cfu_%1
^#21#$: f_cfuoff
^##21#$: f_cfudel
^%*61#$: f_cfn
^%*61%*(%d+)#$: f_cfn_%1
^%*%*61%*(%d+)#$: f_cfn_%1
^%*61%*(%d+)%*(%d+)#$: f_cfn_%1_%2
^%*%*61%*(%d+)%*(%d+)#$: f_cfn_%1_%2
^#61#$: f_cfnoff
^##61#$: f_cfndel
^%*62#$: f_cfo
^%*62%*(%d+)#$: f_cfo_%1
^%*%*62%*(%d+)#$: f_cfo_%1
^#62#$: f_cfooff
^##62#$: f_cfodel
^%*67#$: f_cfb
^%*67%*(%d+)#$: f_cfb_%1
^%*%*67%*(%d+)#$: f_cfb_%1
^#67#$: f_cfboff
^##67#$: f_cfbdel
```