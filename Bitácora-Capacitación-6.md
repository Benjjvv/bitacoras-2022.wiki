En esta Capacitación estudiamos la autonomía en vehículos autónomos para luego implementarlo a nuestro Duckiebot.

Antes de empezar con el desafío 6, terminamos el desafío 4 y 5 que con mi grupo no habíamos finalizado, los cuales tenían como objetivo identificar a un pato y poder calcular a que distancia esta. En el siguiente código, están resueltos estos dos desafíos en donde se recibe una imagen, se encuadra con  
 

````
	def procesar_img(self, msg):
		bridge = CvBridge()
		image = bridge.imgmsg_to_cv2(msg, "bgr8") 
		image_out = cv2.cvtColor(image, cv2.COLOR_RGB2HSV)
		lower_limit = np.array([60, 100, 100])
		upper_limit =np.array( [100, 255, 255])
		mask = cv2.inRange(image_out, lower_limit, upper_limit)
		img_out = cv2.bitwise_and(image, image, mask=mask

		# Aplicar mascara
		kernel = np.ones((5,5), np.uint8)
		img_erode = cv2.erode(mask, kernel, iterations=1)
		img_dilate = cv2.dilate(img_erode, kernel, iterations=1)


		# Definir blobs
		distancia = Point()
		_,contours, hierarchy = cv2.findContours(img_dilate,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)
		for cnt in contours:
			AREA = cv2.contourArea(cnt)
			if AREA>300:
				x,y,w,h = cv2.boundingRect(cnt)
				cv2.rectangle(image, (x,y), (x+w,y+h), (0,255,0), 2)
				z = (480/h)
				distancia.x = x
				distancia.y = y
				distancia.z = z
			else:
				None
````

![IMG_2251](https://user-images.githubusercontent.com/111934592/193732726-f41459af-c747-41b6-b2e9-473a810b544b.jpg){width=40px height=400px}




