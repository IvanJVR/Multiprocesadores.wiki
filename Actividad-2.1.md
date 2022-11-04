# Actividad 2.1

## Introducción

Para esta actividad tenemos que leer imágenes BMP (Windows Bitmap) y usando malos, OpenMP y las diferentes librerías de C generar una imagen volteada horizontalmente y una volteada horizontal y verticalmente.

## Implementación

Para resolver el problema pensamos en resolver diferentes puntos usando pequeñas tareas de forma secuencial; además, buscamos comprender más allá el funcionamiento de las imágenes en C.
Los archivos BMP tienen como característica que los primeros 54 registros especifican los datos de la imagen, diciendo el ancho en pixeles, el alto en pixeles, el tipo de archivos, entre otras cosas; después del encabezado viene toda la información de los valores de la imagen.
Para obtener esta información creamos un arreglo de 54 espacios de caracteres sin signo. Usando la función fread de C indicamos la fuente, el tamaño de cada registro a leer, el número de registros a leer y dónde se van a grabar. Con eso llenamos nuestro arreglo.
Usado la función fseek y ftell nos situamos en el registro final y preguntamos el número de registros en los archivos, de esta forma descubrimos que existe una relación entre los pixeles y el número de registros. Pensemos que cada imagen tiene un acho y un alto en pixeles. Usualmente en los registros la memoria se asigna de forma lineal, y cada uno de esos pixeles tendrá 3 registros por los valores de blue, green y red; por lo tanto, el número total de registros se vuelve la multiplicación del ancho por el alto por 3 más los 54 registros de encabezado.
Sabiendo esto generamos una estructura que contenta los valores de estos 3 registros. Para leer la imagen, creamos una matriz de esta estructura que va a leer la imagen usando fgetc que lee uno de los registros de un archivo aumento el puntero de índice en uno y almacenando el registro en una variable unsigned char.

```C
typedef struct{
    unsigned char b;
    unsigned char g;
    unsigned char r;
}pixel;
```
En la siguiente parte del código usamos la función `fread()` para leer los primeros 54 registros de la imagen y almacenarlos en un arreglo llamado `header` con el que después leeremos el registro 18 y 22 para obtener los 32 bits de cada uno para sacar ancho y alto de la imagen
 
```C
    unsigned char *header;
    header = (unsigned char*)malloc(sizeof(unsigned char)*54);

    fread(header, sizeof(unsigned char), 54, image);

    int width = *(int*)&header[18];
    int height = *(int*)&header[22];

    printf("ancho %d alto %d\n", width, height);
    pixel **pixels = NULL;
    pixels = (pixel**)malloc(sizeof(pixel*)*height);
    for (int i = 0; i < height; i++){
        pixels[i] = (pixel*)malloc(sizeof(pixel)*width);
        if(pixels[i] == NULL){
            printf("Falling malloc");
            exit(-1);
        }
    }
```

Es importe mencionar fputc que funciona al contrario de la lectura, para escribir un registro en un archivo.
Para convertir a escala de grises leemos los 3 registros de un pixel y usamos una relación matemática para obtener un solo valor entre 0 y 255 para después almacenar ese valor en las 3 variables de nuestra matriz. La función `toGrayScale` se encarga de realizar todo este proceso almacenando los valores en una matriz.

```C
void toGrayScale(pixel **pixels, int width, int height, FILE *image){
    unsigned char r, g, b;

    for (int i = 0; i < height; i++){
        for (int j = 0; j < width; j++){
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);

            unsigned char p = 0.21*r+0.72*g+0.07*b;

            pixels[i][j].b = p;
            pixels[i][j].g = p;
            pixels[i][j].r = p;           
        }
    }   
}
```

Para lograr la rotación en los dos ejes tenemos que crear un arreglo que almacene temporalmente los valores de una de las filas o columnas y los intercambie. Con `changeHorizontal(pixel **m, int width, int height, int i)` y `changeVertical(pixel **m, int width, int height, int i)` realizamos estás tareas, como es necesario extraer la imagen intermedia entre el proceso de volteado de la imagen, es necesario separarlas entre estas dos funciones.

```C
void changeHorizontal(pixel **m, int width, int height, int i){
    pixel * array;
    array = (pixel*)malloc(sizeof(pixel)*width);

    for (int j = 0; j < width; j++){
        array[j] = m[i][j];
    }

    for (int j = 0; j < width; j++){
        m[i][j] = array[width - j - 1];
    }

    free(array);
}

void changeVertical(pixel **m, int width, int height, int i){
    pixel * array;
    array = (pixel*)malloc(sizeof(pixel)*height);

    for (int j = 0; j < height; j++){
        array[j] = m[j][i];
    }

    for (int j = 0; j < height; j++){
        m[j][i] = array[height - j - 1];
    }

    free(array);
}
```
## Paralelismo
 
Algunas operaciones no pueden ser realizadas de forma paralela, ya que los hilos acceden de forma aleatoria, y la lectura secuencial sigue el orden del puntero del archivo, por lo que causaría una mala lectura y escritura de la imagen. Por lo que hicimos que un hilo se encargara de realizar las partes secuencial y los demás realizar las operaciones que rotan la imagen. El volteado de la imagen puede ser totalmente paralelo ya que hay un index que seguir y utilizamos variables locales, por lo que podemos dividir la tarea sin temor a un mal acceso de memoria de los hilos.

```C
    #pragma omp parallel
    {
        #pragma omp single
            toGrayScale(pixels, width, height, image);

        #pragma omp barrier

        #pragma omp for ordered
            for(int i = 0; i < height; i++){
                #pragma omp ordered
                    writeImage(pixels, width, height, gs, i);
            }

        #pragma omp for 
            for (int i = 0; i < height; ++i){
                    changeHorizontal(pixels, width, height, i);
            }

        #pragma omp barrier

        #pragma omp for ordered
            for(int i = 0; i < height; i++){
                #pragma omp ordered
                    writeImage(pixels, width, height, horizontal, i);
            }

        #pragma omp for 
            for (int i = 0; i < width; ++i){
                    changeVertical(pixels, width, height, i);
            }

        #pragma omp for ordered
            for(int i = 0; i < height; i++){
                #pragma omp ordered
                    writeImage(pixels, width, height, final, i);
            }

```
## Resultados
Estos fueron los resultados obtenidos de una imagen con 700 pixeles y con una de 2000 pixeles

### Imagen 700



### Imagen 2000