VAEP: Valoración de Acciones en el Fútbol
Este proyecto replica el marco VAEP (Valuing Actions by Estimating Probabilities), propuesto por Decroos et al. (2019) en el artículo Actions Speak Louder than Goals: Valuing Player Actions in Soccer.
VAEP es un enfoque basado en Machine Learning que busca cuantificar el valor de las acciones individuales realizadas por los futbolistas. A diferencia de las estadísticas tradicionales, que suelen centrarse en goles y asistencias, este modelo estima cómo cada acción modifica la probabilidad de que un equipo marque o reciba un gol.


La implementación utiliza aprendizaje supervisado para estimar dos probabilidades:
Probabilidad de marcar: posibilidad de que el equipo anote un gol durante las siguientes 10 acciones.
Probabilidad de recibir un gol: posibilidad de que el equipo contrario anote durante las siguientes 10 acciones.
El valor de cada acción se obtiene a partir de los cambios en estas probabilidades antes y después de realizarla.
Para estimar dichas probabilidades se utiliza CatBoost, un algoritmo de Machine Learning basado en Gradient Boosting.
