```
jaatmind@jaatmind:~/workspace/eternal/tools_output$ dig api-internal.edition.in 

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> api-internal.edition.in
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 17322
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;api-internal.edition.in.	IN	A

;; ANSWER SECTION:
api-internal.edition.in. 300	IN	CNAME	internal-vpn-entry-420998214.ap-southeast-1.elb.amazonaws.com.
internal-vpn-entry-420998214.ap-southeast-1.elb.amazonaws.com. 60 IN A 192.168.11.173
internal-vpn-entry-420998214.ap-southeast-1.elb.amazonaws.com. 60 IN A 192.168.56.123
internal-vpn-entry-420998214.ap-southeast-1.elb.amazonaws.com. 60 IN A 192.168.25.26

;; Query time: 716 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sun Dec 20 09:43:52 IST 2026
;; MSG SIZE  rcvd: 175```

```


1. api-internal.edition.in its not accessable over the inetrnet but it can be access via proxy or a vpn so if u ever encounter a proxy or vpn in their endpoints that the first thing to checl 