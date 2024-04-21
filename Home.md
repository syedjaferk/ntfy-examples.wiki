docker run -p 80:80 -it binwiederhier/ntfy serve



docker run -v cache:/var/cache/ntfy -v -p 80:80 -it binwiederhier/ntfy serve --cache-file /var/cache/ntfy/cache.db

docker run -v cache:/var/cache/ntfy -v lib:/var/lib/ntfy  -p 80:80 -it binwiederhier/ntfy serve --cache-file /var/cache/ntfy/cache.db


Installation
	
	docker run ntfy image:
		docker run -p 80:80 -it binwiederhier/ntfy serve
		docker stop $(docker ps -a -q)
		docker remove $(docker ps -a -q)
		
		docker rmi -f $(docker images -aq)
	

	
	
scrcpy  --max-size=1920 --max-fps=60



body='{"temperature": 65}'
curl \
    -d "You left the house. Turn down the A/C?" \
    -H "Actions: view, Open portal, https://home.nest.com/, clear=true; \
                 http, Turn down, https://api.nest.com/, body='$body'" \
    localhost:8000/kanchilug