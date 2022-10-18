En esta capacitación terminamos los desafíos semanales pendientes para poder empezar con el proyecto final.
En nuestro caso, terminamos los últimos dos desafíos de machine learning y autonomía, para el primero solo nos faltaba cambiar el archivo 'cascade3_LBP.xml' actualizado que esta en material docente. El ultimo desafío que nos faltaba fue el de autonomía en donde quedaba programar que el duckiebot parara a cierta distancia de otro duckiebot, para esto lo hicimos por distintos nodos que se traspasan la información ([nodos](https://github.com/LuisCuevasM/desafios_2022/tree/main/freno)), concluyendo con este código:

````

import rospy #importar ros para python
from std_msgs.msg import String, Int32 #importa mensajes de ROS tipo String y Int32
from geometry_msgs.msg import Twist, Point # importar mensajes de ROS tipo geometry / Twist y Point
from sensor_msgs.msg import Joy # impor mensaje tipo Joy
from geometry_msgs.msg import Twist # importar mensajes de ROS tipo geometry / Twist
from duckietown_msgs.msg import Twist2DStamped 



class Template(object):
	def __init__(self, args):
		super(Template, self).__init__()
		self.args = args
        #sucribir a posicionPato
		self.subpos = rospy.Subscriber("/duckiebot/posicionPato", Point, self.intervenir)
        #sucribir a possible_cmd
		self.subjoy = rospy.Subscriber("/duckiebot/possible_cmd", Twist2DStamped, self.callback)
        #publicar la intrucciones en la ruedas
		self.publiruedas = rospy.Publisher("duckiebot/wheels_driver_node/car_cmd", Twist2DStamped, queue_size = 0)
		self.twist = Twist2DStamped()


        def intervenir(self, msg): 
        	if msg.z < 10:
            		self.twist.omega = 0
			self.twist.v = 0
		self.publiruedas.publish(self.twist)
	
	def callback(self, msg):
		self.twist = msg 
	
        #publicar en las ruedas:
        	
        	
def main():
	rospy.init_node('test1') #creacion y registro del nodo!

	obj = Template('args') # Crea un objeto del tipo Template, cuya definicion se encuentra arriba

	#objeto.publicar() #llama al metodo publicar del objeto obj de tipo Template

	rospy.spin() #funcion de ROS que evita que el programa termine -  se debe usar en  Subscribers


if __name__ =='__main__':
	main()

````

En donde la función 'intervenir' toma la información de la distancia, en esta caso llamada 'z', y si esta llega a ser menor a 10 el duckiebot se detiene.
