以下のように作成します
```yaml
  # nginx
  volumes:
  	- web_data:/var/www/html
  # wordpress
  volumes:
    	- web_data:/var/www/html
  # mariadb
  volumes:
    	- db_data:/var/lib/mysql
    	
  volumes:
  	db_data:
  		driver: local
  		driver_opts:
  			type: none
  			o: bind
  			device: ${PWD}/data/inception_data/db_data
  	web_data:
     		driver: local
     		driver_opts:
     			type: none
     			o: bind
     			device: ${PWD}/data/inception_data/web_data
```