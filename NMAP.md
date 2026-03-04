1. nmap 192.168.1.1
2. nmap scanme.nmap.org
3. nmap 192.168.1.1 192.168.1.2 192.168.1.3
4. nmap 192.168.1.1-254
5. nmap 192.168.1.0/24
6. nmap 192.168.1.0/24 --exclude 192.168.1.1,192.168.1.100
7. nmap -iL targets.txt
8. nmap -iR 500
9. nmap --excludefile exclude.txt 192.168.1.0/24
10. nmap 2001:db8::1 -6
11. nmap 2001:db8::/64 -6
12. nmap -iL targets.txt -iR 100 --exclude bad.txt
13. nmap -sn 192.168.1.0/24
14. nmap -sL 192.168.1.0/24
15. nmap -Pn 192.168.1.1
16. nmap -PS80,443 192.168.1.0/24
17. nmap -PA80,443 192.168.1.0/24
18. nmap -PU53,161 192.168.1.0/24
19. nmap -PE -PP -PM 192.168.1.0/24
20. nmap -PO 192.168.1.0/24
21. nmap -PR 192.168.1.0/24
22. nmap -sn --traceroute 192.168.1.0/24
23. nmap -n -sn 192.168.1.0/24
24. nmap --dns-servers 8.8.8.8 192.168.1.0/24
25. nmap -sn -iR 1000
26. nmap -sS 192.168.1.1
27. nmap -sT 192.168.1.1
28. nmap -sU 192.168.1.1
29. nmap -sA 192.168.1.1
30. nmap -sW 192.168.1.1
31. nmap -sM 192.168.1.1
32. nmap -sN 192.168.1.1
33. nmap -sF 192.168.1.1
34. nmap -sX 192.168.1.1
35. nmap --scanflags PSHACK 192.168.1.1
36. nmap -sI zombie.example.com 192.168.1.1
37. nmap -sY 192.168.1.1
38. nmap -sZ 192.168.1.1
39. nmap -sO 192.168.1.1
40. nmap -b ftp.example.com 192.168.1.1
41. nmap -sS -sU 192.168.1.1
42. nmap -sS -sA 192.168.1.1
43. nmap -sN -sF -sX 192.168.1.1
44. nmap -sS --scanflags URGPSHFIN 192.168.1.1
45. nmap -sI 192.168.1.100:80 192.168.1.1
46. nmap -sU -p 53,123,161 192.168.1.1
47. nmap -sS -p- 192.168.1.1
48. nmap -sT -p 1-1024 192.168.1.1
49. nmap -sU --top-ports 1000 192.168.1.1
50. nmap --port-ratio 0.5 192.168.1.1
51. nmap -p 80,443,22 192.168.1.1
52. nmap -p 1-1000 192.168.1.1
53. nmap -p- 192.168.1.1
54. nmap -p U:53,T:21-25,80,443 192.168.1.1
55. nmap -F 192.168.1.1
56. nmap --top-ports 2000 192.168.1.1
57. nmap -p http,https,smb 192.168.1.1
58. nmap -r 192.168.1.1
59. nmap --exclude-ports 80,443 192.168.1.1
60. nmap -p0- 192.168.1.1
61. nmap -p 1-65535 192.168.1.1
62. nmap -p- --open 192.168.1.1
63. nmap -sS -p 22,80,443 -F 192.168.1.1
64. nmap -sU -p 1-1024 192.168.1.1
65. nmap -p T:1-1024,U:53,161 192.168.1.1
66. nmap -sV 192.168.1.1
67. nmap -sV --version-intensity 9 192.168.1.1
68. nmap -sV --version-light 192.168.1.1
69. nmap -sV --version-all 192.168.1.1
70. nmap -O 192.168.1.1
71. nmap -O --osscan-guess 192.168.1.1
72. nmap -O --osscan-limit 192.168.1.1
73. nmap -A 192.168.1.1
74. nmap -A -T4 192.168.1.1
75. nmap -sV -O -sC 192.168.1.1
76. nmap -sV -O --traceroute 192.168.1.1
77. nmap -A --version-trace 192.168.1.1
78. nmap -sV -p 80 --script banner 192.168.1.1
79. nmap -O -sS -T4 --max-os-tries 1 192.168.1.1
80. nmap -A -p- 192.168.1.1
81. nmap -sC 192.168.1.1
82. nmap --script default 192.168.1.1
83. nmap --script http* 192.168.1.1
84. nmap --script vuln 192.168.1.1
85. nmap --script smb-vuln* 192.168.1.1
86. nmap --script http-sql-injection 192.168.1.1
87. nmap --script dns-brute domain.com
88. nmap -p80 --script http-sitemap-generator scanme.nmap.org
89. nmap --script-args http.useragent="Mozilla" --script http* 192.168.1.1
90. nmap --script whois* example.com
91. nmap -sC --script-trace 192.168.1.1
92. nmap --script-updatedb
93. nmap --script-help http-sql-injection
94. nmap -p445 --script smb-check-vulns.nse --script-args unsafe=1 192.168.1.1
95. nmap -sV --script "default or (discovery and safe)" 192.168.1.1
96. nmap -T4 192.168.1.1
97. nmap -T5 192.168.1.1
98. nmap -T0 192.168.1.1
99. nmap --min-rate 10000 192.168.1.1
100. nmap --max-rate 500 192.168.1.1
101. nmap --min-parallelism 100 192.168.1.1
102. nmap --max-retries 2 192.168.1.1
103. nmap --host-timeout 30m 192.168.1.1
104. nmap --scan-delay 1s 192.168.1.1
105. nmap -T4 --min-hostgroup 256 192.168.1.0/24
106. nmap --initial-rtt-timeout 100ms 192.168.1.1
107. nmap -T3 --max-scan-delay 5s 192.168.1.1
108. nmap -T4 -p- --min-rate 5000 192.168.1.1
109. nmap --max-parallelism 50 192.168.1.1
110. nmap -T2 --max-retries 10 192.168.1.1
111. nmap -f 192.168.1.1
112. nmap --mtu 24 192.168.1.1
113. nmap -D RND:10 192.168.1.1
114. nmap -D 192.168.1.100,192.168.1.101,ME 192.168.1.1
115. nmap -S 192.168.1.100 192.168.1.1 -e eth0 -Pn
116. nmap -g 53 192.168.1.1
117. nmap --data-length 100 192.168.1.1
118. nmap --ttl 64 192.168.1.1
119. nmap --badsum 192.168.1.1
120. nmap --spoof-mac Cisco 192.168.1.1
121. nmap -f -D RND:5 --data-length 50 192.168.1.1
122. nmap --proxies http://proxy1:8080 192.168.1.1
123. nmap --ip-options "S 192.168.1.100" 192.168.1.1
124. nmap -f --scan-delay 500ms -T1 192.168.1.1
125. nmap -sS -D decoy1,decoy2 -f -g 53 192.168.1.1
126. nmap -oN scan.txt 192.168.1.1
127. nmap -oX scan.xml 192.168.1.1
128. nmap -oA results 192.168.1.1
129. nmap -oG grep.txt 192.168.1.1
130. nmap -v -A 192.168.1.1
131. nmap -vvv --reason 192.168.1.1
132. nmap --packet-trace 192.168.1.1
133. nmap --resume results.nmap
134. nmap -A --append-output -oN file.txt 192.168.1.1
135. nmap --iflist
136. nmap -6 -A scanme.nmap.org
137. nmap --privileged
138. nmap -V
139. nmap -h
140. nmap -sS -sV -O -A -T4 -p- -oA fullscan 192.168.1.1
141. nmap -sS -sV -O -sC -T4 --open -oA aggressive 192.168.1.0/24
142. nmap -sU -sS -p- -T3 --script vuln 192.168.1.1
143. nmap -A -T4 -iL scope.txt --min-rate 10000
144. nmap -sS -f -D RND:20 --data-length 32 -g 80 192.168.1.1
145. nmap --script "http* or ssl*" -p 80,443,8443 192.168.1.0/24
146. nmap -Pn -sV --version-all -T5 192.168.1.1
147. nmap -sI zombie:80 -sV -O target
148. nmap -6 -sS -p- -A 2001:db8::/64
149. nmap --top-ports 5000 --min-rate 5000 -oA fastbig 192.168.1.0/24
150. nmap -sS -sU -O -A -T4 -p- --script default,vuln -oA everything 192.168.1.1
151. nmap -sn -Pn --traceroute --reason -T4 -D RND:10 192.168.1.0/24
152. nmap -PS80,443,22 -PA80,443 -PU53,161 -PE -PP -PM -PO -PR --exclude 192.168.1.1 192.168.1.0/24
153. nmap -sn -n --dns-servers 8.8.8.8,1.1.1.1 -iL targets.txt --max-retries 1
154. nmap -sn --spoof-mac 0 192.168.1.0/24
155. nmap -sn -6 -T3 2001:db8::/64
156. nmap -Pn -sn -f --mtu 8 -D RND:20 192.168.1.0/24
157. nmap -sn --min-rate 5000 --max-rate 10000 -T4 192.168.1.0/24
158. nmap -sn --script=targets-asn --reason 8.8.8.8
159. nmap -Pn -sn -g 53 --data-length 50 192.168.1.1
160. nmap -sL -n -iR 10000 --exclude-file bad.txt
161. nmap -sn --packet-trace -T1 192.168.1.1
162. nmap -sn --stats-every 10s 192.168.1.0/24
163. nmap -PE -PP -PM -PO --defeat-icmp-ratelimit 192.168.1.0/24
164. nmap -sn -iL scope.txt -oA discovery --resume discovery.nmap
165. nmap -sn --max-hostgroup 4096 --min-hostgroup 256 10.0.0.0/8
166. nmap -6 -sn -PA80,443 2001:db8::/64
167. nmap -sn -PR --spoof-mac Dell 192.168.1.0/24
168. nmap -Pn -sn --traceroute --script=traceroute-geolocation 8.8.8.8
169. nmap -sn -T0 --scan-delay 5s 192.168.1.1
170. nmap -sn --top-ports 0 192.168.1.0/24
171. nmap -sS -sV -O --version-all --osscan-guess -T4 -p- --open 192.168.1.1
172. nmap -sS -sU -sV -O -A -T3 -p 1-65535 --open -oA fullscan 192.168.1.1
173. nmap -sV --version-intensity 9 --version-light -p 80,443,22,445 192.168.1.1
174. nmap -sS -O --osscan-limit --max-os-tries 5 -T4 192.168.1.0/24
175. nmap -A --version-trace --osscan-guess -T4 scanme.nmap.org
176. nmap -sS -sV -O -sC --script-args http.useragent="Googlebot" 192.168.1.1
177. nmap -sT -p 1-1024 -sV --version-all --reason 192.168.1.1
178. nmap -sS -p- -sV --top-ports 1000 --open -T4 192.168.1.1
179. nmap -sV -O -sC --script=vuln -p 445,139 192.168.1.1
180. nmap -sU -p 53,123,161,500 -sV --version-intensity 5 192.168.1.1
181. nmap -sS -sV -O -A -T5 -p- --min-rate 10000 192.168.1.1
182. nmap -sS -sV --script=ssl* -p 443,8443 192.168.1.1
183. nmap -O --osscan-guess --fuzzy 192.168.1.1
184. nmap -sV -p 80 --script=http* 192.168.1.1
185. nmap -sS -sV -O -T4 --max-retries 1 --host-timeout 10m 192.168.1.0/24
186. nmap -A -p 21-25,80,443,3306,5432 --open 192.168.1.1
187. nmap -sS -sV --version-all -O -T3 --script=default,safe 192.168.1.1
188. nmap -sU -sV -p 1-1024 --top-ports 500 192.168.1.1
189. nmap -sS -O --reason --packet-trace -p 22 192.168.1.1
190. nmap -sV --script=banner -p 1-65535 --open 192.168.1.1
191. nmap -A -T4 -iL targets.txt -oA results
192. nmap -sS -sV -O -sC --script=smb-vuln* -p 445 192.168.1.1
193. nmap -sS -p- -sV -O --min-rate 5000 -T4 192.168.1.1
194. nmap -sV --version-intensity 0 -p 80 192.168.1.1
195. nmap -sS -O -sV -T2 --scan-delay 500ms 192.168.1.1
196. nmap -A --traceroute --script=ssl-heartbleed 192.168.1.1
197. nmap -sS -sU -O -A -T3 -p- 192.168.1.1
198. nmap -sV -O --osscan-guess --max-os-tries 10 192.168.1.1
199. nmap -sS -p 0-65535 -sV --open -T4 192.168.1.1
200. nmap -A -T4 --max-parallelism 100 192.168.1.0/24
201. nmap -T5 --min-rate 30000 --max-rate 50000 -p- 192.168.1.1
202. nmap -T4 --min-hostgroup 1024 --max-hostgroup 4096 192.168.1.0/24
203. nmap -T3 --initial-rtt-timeout 100ms --max-rtt-timeout 500ms 192.168.1.1
204. nmap -T4 --min-parallelism 50 --max-parallelism 200 192.168.1.1
205. nmap -T2 --scan-delay 1s --max-retries 3 192.168.1.1
206. nmap -T5 --defeat-rst-ratelimit -p 1-1000 192.168.1.1
207. nmap -T4 --host-timeout 5m --max-retries 1 192.168.1.0/24
208. nmap -T3 --stats-every 5s --min-rate 10000 192.168.1.0/24
209. nmap -T1 -p- --scan-delay 2s 192.168.1.1
210. nmap -T4 --max-scan-delay 0 192.168.1.1
211. nmap -T5 -p- --min-rate 20000 --open 192.168.1.1
212. nmap -T4 --min-parallelism 100 --max-retries 0 192.168.1.0/24
213. nmap -T2 --initial-rtt-timeout 500ms 192.168.1.1
214. nmap -T5 -iR 500 --min-rate 50000 -p 80
215. nmap -T4 --max-hostgroup 512 192.168.1.0/24
216. nmap -T3 --scan-delay 300ms -p 445 192.168.1.0/24
217. nmap -T5 --packet-trace -p 80 192.168.1.1
218. nmap -T4 --max-rtt-timeout 100ms 192.168.1.1
219. nmap -T1 --max-retries 10 --scan-delay 5s 192.168.1.1
220. nmap -T5 -p- --min-rate 10000 --max-rate 30000 192.168.1.1
221. nmap -sS -f -D RND:30 --data-length 100 -g 53 --ttl 64 192.168.1.1
222. nmap -sS --spoof-mac Cisco -S 192.168.1.100 -e eth0 -Pn 192.168.1.1
223. nmap -sS --mtu 24 --badsum -D RND:10 192.168.1.1
224. nmap -sS -f --ip-options "R" -g 80 192.168.1.1
225. nmap -D ME,192.168.1.100,192.168.1.101 --proxies http://proxy:8080 192.168.1.1
226. nmap -sS --source-port 53 --data-length 50 --ttl 128 192.168.1.1
227. nmap -sI zombie.example.com:80 -sV -O 192.168.1.1
228. nmap -sS -f -D RND:50 --mtu 8 --badsum -T1 192.168.1.1
229. nmap --spoof-mac 0,Apple,0 192.168.1.1
230. nmap -sS --ip-options "S 192.168.1.100" -Pn 192.168.1.1
231. nmap -sS -g 443 --data-length 32 -f -D RND:15 192.168.1.1
232. nmap --proxies socks4://proxy:1080 -sS 192.168.1.1
233. nmap -sS --ttl 1 -f 192.168.1.1
234. nmap -D RND:100 -sS -Pn --source-port 25 192.168.1.1
235. nmap --badsum -f --mtu 16 192.168.1.1
236. nmap -sS -S 10.0.0.1 -e eth0 --spoof-mac 00:11:22:33:44:55 192.168.1.1
237. nmap -f -D RND:20 --scan-delay 1s -T1 192.168.1.1
238. nmap --ip-options "L 8 192.168.1.100" 192.168.1.1
239. nmap -sS -g 123 --data-length 200 192.168.1.1
240. nmap -sS --proxies http://proxy1,http://proxy2 -D RND:5 192.168.1.1
241. nmap -sV --script vuln,exploit,auth -p- --script-args unsafe=1 192.168.1.1
242. nmap -p 80,443 --script http* --script-args http.useragent="Mozilla/5.0" 192.168.1.1
243. nmap --script smb* --script-args smbusername=admin,smbpassword=pass 192.168.1.1
244. nmap -p 445 --script smb-vuln* --script-args unsafe=1,smbdomain=WORKGROUP 192.168.1.1
245. nmap --script dns-brute --script-args dns-brute.threads=50 domain.com
246. nmap -p 443 --script ssl* --script-args ssl-enum-ciphers.delay=0 192.168.1.1
247. nmap --script http-sql-injection,http-xssed --script-args http-sql-injection.maxpagecount=100 192.168.1.1
248. nmap --script=default,safe,vuln -sV 192.168.1.1
249. nmap --script=http-sitemap-generator --script-args http-sitemap-generator.maxdepth=5 192.168.1.1
250. nmap -p 21 --script ftp* --script-args ftp-anon.maxlist=1000 192.168.1.1
251. nmap --script=ssh* -p 22 192.168.1.1
252. nmap --script=ms-sql* --script-args mssql.instance=SQL2019 192.168.1.1
253. nmap --script=ldap* -p 389 192.168.1.1
254. nmap --script=oracle* -p 1521 192.168.1.1
255. nmap --script=afp* -p 548 192.168.1.1
256. nmap -sV --script "http* or ssl*" -p 80,443 192.168.1.1
257. nmap --script-help "http-*" | less
258. nmap --script-updatedb
259. nmap --script "discovery and safe" -sV 192.168.1.1
260. nmap --script-args http.useragent="curl",http.maxpagecount=500 --script http* 192.168.1.1
261. nmap -A -oA scan-$(date +%Y%m%d) -T4 192.168.1.1
262. nmap -oX - -A 192.168.1.1 | tee scan.xml
263. nmap -oG grepable.txt -oN normal.txt -oX xml.xml -oA all 192.168.1.1
264. nmap --append-output -oN scan.log -A 192.168.1.1
265. nmap -v -vvv --reason -A 192.168.1.1
266. nmap --packet-trace --reason 192.168.1.1
267. nmap -oX - -p80 192.168.1.0/24 | grep open
268. nmap -oN - --stats-every 30s 192.168.1.1
269. nmap --resume scan.nmap
270. nmap -oA results --script-trace 192.168.1.1
271. nmap -A -oG - | grep "open" > openports.txt
272. nmap --iflist
273. nmap -V
274. nmap -h | less
275. nmap -A -T4 -oA full-$(date +%F) --open 192.168.1.0/24
276. nmap -6 -sS -sV -O -A -T4 2001:db8::1
277. nmap -6 -sU -p 53,123,161 2001:db8::/64
278. nmap -6 --script=default,safe -p- 2001:db8::1
279. nmap -6 -sn 2001:db8::/64
280. nmap -sS -6 -sV -O --traceroute 2001:db8::1
281. nmap -sS -6 -D RND:10 2001:db8::1
282. nmap -6 -A -T4 -p- --open 2001:db8::1
283. nmap -4 -6 192.168.1.1 2001:db8::1
284. nmap -6 --script ipv6* 2001:db8::1
285. nmap -6 -sT -Pn 2001:db8::1
286. nmap -6 -sS -f 2001:db8::1
287. nmap -6 -sn --traceroute 2001:db8::/64
288. nmap -6 -A --version-all 2001:db8::1
289. nmap -6 -p- -T3 2001:db8::1
290. nmap -4 -6 -A -T4 scanme.nmap.org
291. nmap -sS -sV -O -A -T4 -p- --script vuln --open -oA nuclear 192.168.1.1
292. nmap -sS -sU -O -sV -A -T4 -p- --script "default or vuln" --min-rate 5000 192.168.1.1
293. nmap -A -T5 -iR 1000 -p 80,443 --script http* -oA randomweb
294. nmap -sS -f -D RND:50 --data-length 100 -g 53 -T1 -p- 192.168.1.1
295. nmap -sV --script smb-vuln*,http-vuln* -p 80,443,445 192.168.1.0/24
296. nmap -Pn -sS -O -sV -A --script default,vuln -T4 -oA complete 192.168.1.1
297. nmap -sS -sU -p- -A -T3 --min-rate 1000 192.168.1.1
298. nmap --script "http* and not http-brute" -p 80,443 192.168.1.1
299. nmap -A -T4 --max-parallelism 200 -iL scope.txt
300. nmap -sS -O -sV --script vuln -p- -T4 --open -oA everything 192.168.1.1