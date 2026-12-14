---
enable: true
title: "¿Tienes un Proyecto o Quieres Establecer un Convenio?"
description: "Acércate a CINSDEI. Estamos comprometidos con impulsar soluciones para el sector público y privado a través del conocimiento y la investigación."
officeHours: "Horario de Atención: Lunes a Viernes: 8:00 AM - 6:00 PM"

formTitle: "Formulario de Contacto y Vinculación"
formDescription: "Cuéntanos sobre tu institución, empresa o proyecto y un asesor se pondrá en contacto a la brevedad."

form:
  emailSubject: "Nueva solicitud de contacto - CINSDEI"
  submitButton:
    enable: true
    label: "Enviar Mensaje"
    class: "w-full justify-center rounded-md"
    hoverEffect: "magnetic-text-flip"

  inputs:
    - label: "Nombre completo"
      name: "Name"
      placeholder: "Tu nombre completo"
      required: true
      halfWidth: true
    - label: "Correo electrónico"
      name: "Email"
      placeholder: "tucorreo@ejemplo.com"
      type: "email"
      required: true
      halfWidth: true
    - label: "Institución o Empresa"
      name: "Organization"
      placeholder: "Nombre de tu municipio o empresa"
      halfWidth: true
    - label: "Sector de interés"
      name: "Sector"
      placeholder: "Sector Público / MiPyME / Vinculación Académica"
      halfWidth: true

  textarea:
    label: "Detalles del proyecto o consulta"
    name: "Message"
    placeholder: "¿Cómo podemos ayudarte o qué convenio te interesa explorar?"
    required: true
---
