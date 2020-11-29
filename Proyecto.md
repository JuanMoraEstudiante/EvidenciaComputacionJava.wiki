Uso de paciente
	Iniciar aplicación
		Solicitar usuario
		Solicitar contraseña
		Verificar usuario y contraseña
		Si no coinciden regresar a registro de usuario
		Paciente selecciona pestaña de crear cita
		Iniciar método crear cita
			Preguntar al paciente la fecha de la cita
			Preguntar la hora de la cita
			Preguntar especialidad deseada
			Preguntar motivo de su cita
			Iniciar emparejar con doctor
				Si no hay doctores disponibles esa hora	
					Mostrar opciones de hora para doctores esa fecha
					Si no hay doctores disponibles esa fecha
						Mostrar fechas y horas disponibles
						Retornar cita programada
					Retornar cita programada
			Fin de emparejamiento
		Confirmar cita al paciente
		Mandar información de cita al doctor
	Finalizar aplicación

Uso administrador
	Iniciar aplicación
		Solicitar usuario
		Solicitar contraseña
		Verificar usuario y contraseña
		Si no coinciden regresar a registro de usuario
		Solicita dar de alta un doctor
			Preguntarle el nombre del doctor
			Preguntar especialidad del doctor
			Preguntar correo del doctor
			Generarle una contraseña
			Guardar información del doctor
			Confirmar la alta del doctor
		Fin de solicitud
	Finalizar aplicación			
