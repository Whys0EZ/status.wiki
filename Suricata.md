
# 1. Suricata Rules » Rules Format

drop tcp $HOME_NET any -> $EXTERNAL_NET any (msg:”ET TROJAN Likely Bot Nick in IRC (USA +..)”; flow:established,to_server; flowbits:isset,is_proto_irc; content:”NICK “; pcre:”/NICK .*USA.*[0-9]{3,}/i”; reference:url,doc.emergingthreats.net/2008124; classtype:trojan-activity; sid:2008124; rev:2;)
- Action : drop
- Header : tcp $HOME_NET any -> $EXTERNAL_NET any
- Rule option : 
1.1 Meta Keyword
- msg : Đưa ra thông tin cảnh báo khi matching với "sid"
- sid : chữ kí riêng của mỗi rule, được thể hiện bằng số, có thể tạo sid từ 1000000->1999999 để tránh trùng với sid đã có
- rev : version của sid
- classtype : phân loại các quy tắc và cảnh báo (classtype:trojan-activity; ->classification:Web Application Attack;  priority:1;)

