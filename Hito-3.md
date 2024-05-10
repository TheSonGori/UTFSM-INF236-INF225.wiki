# Nueva HU
## HU 06 Inicio de Sesión
### Caso Medico (Puede ver las 3 HU implementadas)
[![Medico.gif](https://i.postimg.cc/wv52M5F4/Medico.gif)](https://postimg.cc/tZTWmxKF)

### Caso paciente (Puede ver las 2 HU implementadas)
[![Paciente.gif](https://i.postimg.cc/5thK62Jy/Paciente.gif)](https://postimg.cc/kVyvH9BP)

# Pruebas Unitarias
**[Acceso directo a la carpeta TEST](https://github.com/TheSonGori/UTFSM-INF236-INF225/tree/unittest/test)**

## CLASS EXAMENES TESTS HU 03 Programación Eficiente para el Personal de Salud HU
[![Examenes-Tests.png](https://i.postimg.cc/d0wPx3bd/Examenes-Tests.png)](https://postimg.cc/hXy5JDPP)
```python
# Explicacion inputs
        cls.base_url ='http://127.0.0.1:8000/api/examenes-medicos/'
        cls.valid_url_empty_response=cls.base_url+'2020-10-10/Radiografia'
        cls.valid_url_nonempty_response=cls.base_url+'2024-04-20/Ecografia'
        cls.valid_response_data=[
            {"hora_examen": 2 },
            {"hora_examen": 0},
            {"hora_examen": 12}
        ]
```
![Screenshot](https://github.com/TheSonGori/UTFSM-INF236-INF225/blob/main/test/screenshot.png?raw=true)
## CLASS LOGINTESTS HU 06 Inicio de Sesión
[![Login-Tests.png](https://i.postimg.cc/W48LLjVy/Login-Tests.png)](https://postimg.cc/R3WbKkN1)
```python
# Explicacion inputs
        cls.base_url ='http://127.0.0.1:8000/api/login/'
        cls.valid_response_data={
            "token": "f6418a02189ae17629ca053c868e5e3546687c5a",
            "user_type": "medico"
            }
        cls.invalid_response_data={
            "error": "Invalid email or password."
            }
        
        cls.valid_source_destination_request_data={
            "email": "Medico@gmail.com",
            "password":"12345"
            }
        cls.invalid_source_destination_request_data={
            "email": "Medico@gmail.com",
            "password":"Medico"
            }
```