## ¿Cómo participar?

En primer lugar, es necesario entrar en nuestros canales de [slack](https://join.slack.com/t/bioinfo2021wp2/shared_invite/zt-r3pt4pgg-dDiXcO4ZiJbFbIls73uBVg) y contactar con los coordinadores de los WPs: Carlos Ruiz ([cruizarenas@unav.es](mailto:cruizarenas@unav.es)), Pablo Mínguez ([pablo.minguez@quironsalud.es](mailto:pablo.minguez@quironsalud.es)) y Daniel López ([daniel.lopez.lopez@juntadeandalucia.es](mailto:daniel.lopez.lopez@juntadeandalucia.es)). Para colaborar, será necesario solicitar una invitación para poder subir cambios al repositorio. 

La metodología de trabajo consiste en realizar diferentes tares que se encuentran en el apartado [issues](https://github.com/CIBERER/GdTBioinfo-nf-cnvs/issues). Los issues están clasificados en tres categorías principales, ordenados de menor a mayor dificultad:

- Módulos: los módulos incorporan un nuevo software o comando al entorno de nextflow. Definen una tarea concreta que se ejecutará en nextflow. 
- Subworkflows: los subworkflows son un conjunto de módulos que desempeñan una tarea concreta. 
- Modificaciones de la pipeline: Estas tareas consistirían en añadir funcionalidades a la pipeline, como un nuevo subworkflow o diferentes opciones del flujo de datos, o en modificar aspectos generales de la pipeline como la configuración.

Una vez hemos decidido en qué issue queremos trabajar, debemos [asignarnos al issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/managing-issues/assigning-issues-and-pull-requests-to-other-github-users#assigning-an-individual-issue-or-pull-request). La asignación de los issues sirve para que el resto de colaboradores sepamos en qué issues se están trabajando y evitar duplicar trabajo. 

A continuación, ya podemos trabajar en resolver el issue en cuestión. En la wiki, encontraréis más información sobre como implementar [módulos](https://github.com/CIBERER/GdTBioinfo-nf-cnvs/wiki/Nuevos-m%C3%B3dulos). La implementación de subworkflows es muy similar, usando las herramientas de nf-core relacionadas con los subworkflows.

Para poder mantener la estabilidad del repositorio, las aportaciones se harán creando ramas y haciendo pull request a la rama devel. Tenéis más información del proceso [aquí](https://github.com/CIBERER/GdTBioinfo-nf-cnvs/wiki/How-to-contribute).

Finalmente, hemos definido unas [guías](https://github.com/CIBERER/GdTBioinfo-nf-cnvs/wiki/Pipeline-Implementation-Guidelines) de la estructura que tiene que tener el código que implementemos en este repositorio. Es muy recomendable leer estas guías antes de empezar a programar.

## ¿Por dónde empiezo?

Hemos preparado una pequeña introducción a Nextflow que os servirá para poder empezar a trabajar. En el [repositorio](https://github.com/yocra3/nextflow_introduction/) encontraréis una presentación powerpoint y unos cuántos ejemplos de scripts en nextflow. Estos scripts se pueden ejecutar y servirán para profundizar en el aprendizaje. En la presentación se incluyen diferentes enlaces con otros recursos para seguir aprendiendo.

Si ya tenemos conocimiento de nextflow, el siguiente paso es empezar a implementar un [módulo](https://github.com/CIBERER/GdTBioinfo-nf-cnvs/wiki/Nuevos-m%C3%B3dulos). Los módulos implican principalmente la definición de un proceso y la implementación de los tests. La implementación de los tests comporta definir canales y ejecutar procesos. Por lo tanto, aprenderemos a trabajar con las dos partes principales de nextflow, en un escenario simple.

Finalmente, ya podremos pasar a definir subworkflows. Los subworkflows implican diferentes procesos y habitualmente requirirán el manejo y transformación de canales, tareas de mayor complejidad.
