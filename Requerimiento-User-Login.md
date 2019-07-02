# Requerimiento User Login

**Estatus**: `En Marcha`
**Responsable**: Miguel Vazquez

**BPMN**:

![Diagrama](https://sparxsystems.com/enterprise_architect_user_guide/14.0/images/business-process-diagram-with-lanes-8364.png)

**Workflow:**
1. El usuario introduce sus credenciales 
1. El sistema  envia la solicitud a  Active Directory
1. El Active Directory verifica que las credenciales sean las correctas

**Criterios de aceptacion:**
* Solamente usuarios con el Rol de AppMovil tendrán acceso
* Si el usuario no tiene acceso se mostrará mensaje de error 

**Mockups:**



**Notas:**