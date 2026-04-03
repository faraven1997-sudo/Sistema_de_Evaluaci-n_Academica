Algoritmo Notas_primer_semestre
	Definir nombre Como cadena 
	Definir documento Como Entero
	definir nota1, nota2, nota3, calificacion Como Real
	
	Escribir "nombre completo"
	Leer nombre
	Escribir "Documento sin puntos"
	Leer documento
	Escribir "calificacion 1"
	Leer nota1
	Escribir "calificacion 2"
	Leer nota2
	Escribir "calificacion 3"
	Leer nota3
	

	calificacion = (nota1 + nota2 + nota3) / 3
	
	Si calificacion < 0.0 y calificacion > 5.0 Entonces
		Escribir "valor no valido"
	SiNo
		escribir "su calificacion es: ", calificacion
		
	Fin Si
	
	leer calificacion
	
	
	// Clasificación del Aprendiz
	
	Si calificacion >= 4.8 Entonces
		Escribir "SOBRESALIENTE - Candidato a Beca"
	SiNo
		Si calificacion >= 4.0  Entonces
			Escribir "EXCELENTE - Felicitaciones"
		SiNo
			Si calificacion >= 3.5 Entonces
				Escribir "BUENO - Sigue adelante"
			SiNo
				Si calificacion >= 3.0 Entonces
					Escribir "REGULAR - Necesita mejorar"
				SiNo
					Si calificacion < 3.0 Entonces
						Escribir "DEFICIENTE - Requiere refuerzo urgente"
					SiNo
						Escribir "repite el año"
					Fin Si
				Fin Si
			Fin Si
		Fin Si
	Fin Si
	
	
	// lectura numeros mayores y menores
	
	Definir total,a,b,n,x Como Entero
	Escribir "Ingresa el total de numeros"
	leer total
	x = 1
	Mientras x <= total Hacer
		Escribir "Ingresa un numero"
		leer n
		si x == 1 Entonces
			a = n
			b = n
		SiNo
			si n > a Entonces
				a = n
			SiNo
				si n < b Entonces
					b = n
				FinSi
			FinSi
		FinSi
		x = x + 1
	FinMientras
	Escribir "El numero mayor es: ",a
	Escribir "El numero menor es: ",b
	
	
	// reporte Final
	
	
escribir "         REPORTE ACADÉMICO - SENA         "
	
Escribir "su nombre es: ", nombre
Escribir "su documento es: ", documento
Escribir "su calificacion es: ", calificacion
Escribir "su nota 1 es: ", nota1
escribir "su nota 1 es: ", nota2
escribir "su nota 1 es: ", nota3
Escribir "El nota mayor es: ",a
Escribir "El nota menor es: ",b


	
	
	
FinAlgoritmo
