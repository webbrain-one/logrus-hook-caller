

# logrus-hook-caller
[![Go Report Card](https://goreportcard.com/badge/github.com/zhl11b/logrus-hook-caller)](https://goreportcard.com/report/github.com/zhl11b/logrus-hook-caller)

Hace que logrus muestre el número de línea y el nombre del archivo, sin importar si usas logrus.Debugf("xx") o logrus.Withfield("xx","xx").Debugf("xx")

¡Cuidado! Dado que la profundidad de llamada de Debugf o Debugln es diferente a la de Debug, debes usar Debugf en lugar de Debug para obtener la información correcta del origen de la llamada.
<br/>¡¡Atención!! La profundidad de llamada de Debug, Debugln y Debugf es diferente. Por lo tanto, es necesario usar Debugf en lugar de Debug para que se muestre correctamente el número de línea.
