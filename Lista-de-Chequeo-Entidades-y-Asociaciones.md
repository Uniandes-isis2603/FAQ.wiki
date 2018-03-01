# Lista de Chequeo Entidades y Asociaciones

|  Elemento por revisar|   Descripción   |  Comentario |
:--------------------|:------------|:--------|
|Atributos tipo Date | Deben estar anotados con 
|@OneToMany| Los atributos con anotación @OneToMany (si son bidireccionales) deben tener un mappedBy="xyz" de la relación inversa y un cascade = CascadeType.PERSIST o  cascade = CascadeType.ALL dependiendo del caso|
| | Hay que verificar que en la clase destino de la relación existe un atributo llamado xyz con el tipo del origen y que este atributo está anotado con @ManyToOne|