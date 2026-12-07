<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión del <em>endomarketing</em>, la comunicación interna, sus públicos, mensajes, rutas, obstáculos y elementos del plan de comunicación interna.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            'Una empresa busca que sus empleados recomienden voluntariamente sus productos. ¿Qué estrategia debe fortalecer?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Publicidad exterior', esCorrecta: false },
            { id: 'b', texto: '<em>Endomarketing</em>', esCorrecta: true },
            { id: 'c', texto: 'Distribución comercial', esCorrecta: false },
            {
              id: 'd',
              texto: 'Investigación de consumidores',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            '¿Qué propósito cumple el <em>endomarketing</em> respecto a los colaboradores?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Ampliar la cobertura de ventas externas.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Incrementar la frecuencia de anuncios externos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Identificar competidores directos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Fortalecer el sentido de pertenencia.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Una organización divulga manuales que explican las responsabilidades de cada cargo. ¿Qué enfoque de comunicación interna aplica?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Funciones de los cargos.', esCorrecta: true },
            {
              id: 'b',
              texto: 'Entrega de valor al mercado.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Bienestar institucional.', esCorrecta: false },
            { id: 'd', texto: 'Promoción externa.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            'Una empresa explica a sus empleados por qué los clientes prefieren sus servicios. ¿Qué enfoque desarrolla?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Administración de formatos.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Funciones de los cargos.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Entrega de valor al mercado.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'Bienestar institucional.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            '¿Qué acción corresponde al enfoque institucional de la comunicación interna?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Explicar las ventajas comerciales del producto.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Divulgar los programas de bienestar empresarial.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Describir las tareas específicas de un vendedor.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Analizar los hábitos de compra de clientes.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            'Un proveedor utiliza elementos de la marca en sus actividades. ¿Cómo debe considerarse en la comunicación interna?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Como consumidor final exclusivamente.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Como competidor de la organización.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Como integrante de la junta directiva.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Como colaborador externo vinculado a la identidad corporativa.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Un supervisor participa también en el grupo deportivo de la empresa. ¿Qué característica del público interno representa?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Multifuncional.', esCorrecta: true },
            { id: 'b', texto: 'Dinámico.', esCorrecta: false },
            { id: 'c', texto: 'Heterogéneo.', esCorrecta: false },
            { id: 'd', texto: 'Interconectado.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Un equipo cambia de integrantes y modifica sus comportamientos con el tiempo. ¿Qué característica presenta?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Multifuncional.', esCorrecta: false },
            { id: 'b', texto: 'Heterogéneo.', esCorrecta: false },
            { id: 'c', texto: 'Dinámico.', esCorrecta: true },
            { id: 'd', texto: 'Interconectado.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            'La empresa comunica un nuevo procedimiento para registrar pedidos. ¿Qué tipo de comunicación emplea?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Corporativa.', esCorrecta: false },
            { id: 'b', texto: 'Operativa.', esCorrecta: true },
            { id: 'c', texto: 'Publicitaria externa.', esCorrecta: false },
            { id: 'd', texto: 'Comercial externa.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'El equipo de comunicaciones prepara una pieza sobre el aniversario de la empresa y su cultura. ¿Qué tipo de comunicación desarrolla?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Operativa.', esCorrecta: false },
            { id: 'b', texto: 'Financiera externa.', esCorrecta: false },
            { id: 'c', texto: 'Comercial externa.', esCorrecta: false },
            { id: 'd', texto: 'Corporativa.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'Se debe informar a toda la organización sobre una norma de aplicación común. ¿Qué clase de mensaje corresponde?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'General.', esCorrecta: true },
            { id: 'b', texto: 'Segmentado por cargo.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Segmentado por departamento.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Individual.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'Una capacitación está dirigida únicamente al equipo de logística. ¿Qué clase de mensaje debe utilizarse?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'General para toda la empresa.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'General para todos los colaboradores.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Segmentado para el área de logística.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'General para todos los departamentos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            'Los operarios presentan propuestas de mejora a la gerencia. ¿Qué ruta sigue la información?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Horizontal.', esCorrecta: false },
            { id: 'b', texto: 'Ascendente.', esCorrecta: true },
            { id: 'c', texto: 'Descendente.', esCorrecta: false },
            { id: 'd', texto: 'Externa.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'Dos coordinadores del mismo nivel jerárquico acuerdan cambios en un proceso. ¿Qué ruta utilizan?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Descendente.', esCorrecta: false },
            { id: 'b', texto: 'Ascendente.', esCorrecta: false },
            { id: 'c', texto: 'Externa.', esCorrecta: false },
            { id: 'd', texto: 'Horizontal.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            'La dirección comunica nuevas disposiciones a los trabajadores. ¿Qué ruta de información aplica?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Descendente.', esCorrecta: true },
            { id: 'b', texto: 'Horizontal.', esCorrecta: false },
            { id: 'c', texto: 'Ascendente.', esCorrecta: false },
            { id: 'd', texto: 'Externa.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Los empleados pierden interés debido al envío excesivo de comunicados. ¿Qué obstáculo se presenta?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Falta de recursos técnicos.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Ausencia de indicadores.', esCorrecta: false },
            { id: 'c', texto: 'Saturación de mensajes.', esCorrecta: true },
            {
              id: 'd',
              texto: 'Falta de identidad corporativa.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Una empresa define las fechas en que difundirá sus mensajes internos. ¿Qué elemento del plan está desarrollando?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Medición.', esCorrecta: false },
            { id: 'b', texto: 'Programación.', esCorrecta: true },
            { id: 'c', texto: 'Público objetivo.', esCorrecta: false },
            { id: 'd', texto: 'Recursos necesarios.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'El equipo aplica mecanismos de realimentación para determinar si los mensajes fueron comprendidos. ¿Qué elemento del plan ejecuta?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Estrategias.', esCorrecta: false },
            { id: 'b', texto: 'Áreas.', esCorrecta: false },
            { id: 'c', texto: 'Mensajes clave.', esCorrecta: false },
            { id: 'd', texto: 'Medición.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'Una fábrica necesita informar a operarios que realizan trabajos manuales y no utilizan computadores durante su jornada. ¿Qué medio es pertinente?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Carteleras.', esCorrecta: true },
            { id: 'b', texto: 'Intranet.', esCorrecta: false },
            { id: 'c', texto: 'Correo electrónico', esCorrecta: false },
            { id: 'd', texto: 'Blog corporativo', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'La empresa requiere centralizar manuales, directorios y normas internas en una plataforma de consulta. ¿Qué medio debe implementar?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Revista interna impresa.', esCorrecta: false },
            { id: 'b', texto: 'Reuniones informativas.', esCorrecta: false },
            { id: 'c', texto: 'Intranet.', esCorrecta: true },
            { id: 'd', texto: 'Carteleras.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión del componente formativo.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos del componente y realice nuevamente el cuestionario.',
    },
  }),
}
</script>
