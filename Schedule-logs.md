### 2017/08/10
* Dataset 2 - Dataset 2 contains logs with lines that have same id. These logs with the same id are not same. They differ in notary columns. 
Exmaple:
`Old ssl:
1464726593.843544	CPZTD12iTfxSUwgDu	147.32.83.219	51926	216.58.198.138	443	TLSv12	TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256	secp256r1	-	F	-	-	T	FGtJc0253diw2EyK05,F7vlvS1SnTfaHGB8u7,Fkv5fz46UCr3M22av8	(empty)	CN=*.googleapis.com,O=Google Inc,L=Mountain View,ST=California,C=US	CN=Google Internet Authority G2,O=Google Inc,C=US	-	-	ok	16941	16952	12	T

New ssl:
1464726593.843544	CPZTD12iTfxSUwgDu	147.32.83.219	51926	216.58.198.138	443	TLSv12	TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256	secp256r1	-	F	-	-	T	FGtJc0253diw2EyK05,F7vlvS1SnTfaHGB8u7,Fkv5fz46UCr3M22av8	(empty)	CN=*.googleapis.com,O=Google Inc,L=Mountain View,ST=California,C=US	CN=Google Internet Authority G2,O=Google Inc,C=US	-	-	ok	-	-	-	-`

