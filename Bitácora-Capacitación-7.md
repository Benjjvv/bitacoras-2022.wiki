En esta Capacitación estudiamos acerca del Machine Learning, que es y sus aplicaciones. Para luego implementar a nuestro Duckiebot un mejor sistema de reconocimiento de patos como desafío semanal, el código que avanzamos como grupo es el siguiente:

````
class Template (object):
	def__init__(self, args):
	super (Template, self).__init__()
	selt.aras = aras
	#suscriber a la camara
	self.Sub_Cam = rospy.Subscriber(" /duckiebot/camera node/imaqe/rec", Image, self.callback)
	#publicar (por definir donde)
	self.pub_img = rospy.Publisher(" /duckiebot/camera_node/image/imagen_publi", Image, queue_size = 10)
	self.detector = cv2. Cascadeclasssfier("/home/duckiebot/duckietown/catkin_ws/src/desafios2022|/src/cascade3LBP'.xmi")

	def callback(self ‚msg):
	bridge = CvBridge()
	image = bridge. imgmsg_to_cvz(msg, "bgr8")
	img gray = cv2.cvtColor (image, cv2.COLOR_BGR2GRAY)
	dets = self.detector.detechultiscale(ing_gray, 1.3, 10)
	for (x,y,w,h) in dets:
		if w < 100 and h < 100:
			Cv2. rectangle (image, (x,y), (x+w,y+h), (0,255,0), 2)

	msg = bridge.cv2_to_imgmsg(img_gray,"monog" )
	self.pub_img.publish(msg)
	msg = bridge.cv2_to_imgnsg(image, "bgr8")
	self.pub_img2.publish(msg)


def main():
	rospy.init_node('test') #creacion y registro del nodo!

	obj = Template ( 'args') # Crea un objeto del tipo Template, cuya definicion se encuentra arriba

if_name_ =='_main_':
	main()

````


