
# test title
## > test quote
## > hhh
## > test table
> | 序号 | 英/美                      | 印度式                     | 映射关系     |
> | ---- | -------------------------- | -------------------------- | ------------ |
> | 1    | /ˈdɒktə(r)/ doctor         | /dʌktə(r)/ doctor          | /ɒ/->/ʌ/     |
> | 2    | /fəʊn/ phone most goat     | /fɔn/ fon most got         | /əʊ/->/ɔ/    |
> | 3    | /beɪkt/ baked Monday       | /bigd/ biked Mondi         | /eɪ/->/i/    |
> | 4    | /tʃæt/ chat                | /tʃed/ chat                | /æ/->/e/     |
> | 5    | /sʌtʃ/ such                | /sətʃ/ serch               | /ʌ/->/ə/     |
> | 6    | /θæŋks/ thanks three       | /dæŋks/ danks dree         | /θ/ th->d    |
> | 7    | /ˈteɪbl/ table             | and /deɪbl/ dable          | t->d         |
> | 8    | /ˈtræfɪk/ traffic intruder | /ˈdræfɪk/ draffic indruder | /tr/->/dr/   |
> | 9    | /rʌf/ rough                | /də(r)ʌf/                  | 卷舌好难     |
> | 10   | /ʃuː/ shoe                 | /suː/ soo                  | sh->s        |
> | 11   | /ˈkʌmpəni/ company contact | /ˈgʌmpəni/ gompany contact | /k/->/g/     |
> | 12   | /w/ water work             | /v/ vater vork             | /w/->/v/     |
> | 13   | /ˈverɪfaɪ/ verify          | /ˈvelɪfaɪ/ velify          | /r/->/l/     |
> | 14   | /ˈpɜːsn/ person            | /ˈbɜːsn/ berros            | /p/->/b/     |
> | 15   | /ˈteɪbl/ table example     | /ˈdeɪbə/ daber examber     | /l/ le->/ə/  |
> | 16   | /ˈɪərə/ era                | /'elə/ ela                 | 双元音规律？ |
> | 17   | /'vaɪələns/ violence       | /'veləns/ velence          | 双元音规律？ |
> |      |                            |                            |              |

## test source code

```#test code
#charset koi8-r;  
#access_log  /var/log/nginx/log/host.access.log  main;  
  
location / {  
    root   /usr/share/nginx/html;
    index  index.html index.htm;  
 
}  
  
#error_page  404              /404.html;  
  
# redirect server error pages to the static page /50x.html  
#  
error_page   500 502 503 504  /50x.html;  
location = /50x.html {  
    root   /usr/share/nginx/html;  
}