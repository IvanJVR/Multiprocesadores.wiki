# Actividad 2.2

## Introducción

En esta actividad se espera utilizar imágenes en formato BMP (Windows Bitmap) de un tamaño pequeño (< 700 pixeles) y de gran tamaño (>2000 pixeles) y hacer el efecto de difumado (Blurring) y rotación en eje horizontal.
Se pretende generar 20 imágenes: 10 con el efecto de difuminado aumentando cada vez más y las otras 10 con el efecto aumentando paulatinamente pero con la rotación.
Se tiene que medir el tiempo generado por esta tarea con un programa secuencial y otro que utilice threads con OpenMP.

## Implementación

Para la implementación utilizamos la misma estructura que para la actividad 2.1: una estructura llamada pixel que contiene 3 unsigned char r, g, b para almacenar el valor de los registros.
Leemos el ancho y el alto del encabezado de la imagen haciendo una lectura de los registros.

```C
typedef struct{
    unsigned char b;
    unsigned char g;
    unsigned char r;
}pixel;
```
```C
    unsigned char *header;
    header = (unsigned char*)malloc(sizeof(unsigned char)*54);

    fread(header, sizeof(unsigned char), 54, image);

    int width = *(int*)&header[18];
    int height = *(int*)&header[22];

    fseek(image, 54, SEEK_SET);

    pixel **pixels = createMatrix(width, height);

    for (int i = 0; i < N; i++){
        for (int j = 0; j < 54; j++){
            fputc(header[j], imagesResult[i]);   
        }
    }
```

Para hacer el efecto de difuminado tenemos que tomar los valores en un área cuadrada de los pixeles y obtener el promedio del valor de esos pixeles, posteriormente asignar ese valor en el pixel. Para ejemplificar la lógica del blurring hacemos el siguiente diagrama.
Pensemos en una venta de 3 x 3 y una imagen de 5 x 5
![Diagrama de Agrandamiento de Imagen](https://user-images.githubusercontent.com/71679421/200047979-72e5fc62-30a9-4761-91d5-947e41659a43.PNG)

Funciones necesarias para la imagen aumentada
```C
pixel **createPadding(pixel **m, int width, int height, int padding){
    pixel **p = createMatrix(width, height);
    setZeros(p, width, height);
    setCenter(p, m, width, height, padding);

    return p;
}

pixel **createMatrix(int width, int height){
    pixel **m = (pixel**)malloc(sizeof(pixel*)*height);
    
    if(m == NULL){
        printf("Falling malloc\n");
        exit(-1);
    }

    for (int i = 0; i < height; i++){
        m[i] = (pixel*)malloc(sizeof(pixel)*width);
        if(m[i] == NULL){
            printf("Falling malloc");
            exit(-1);
        }
    }

    return m;
}
```
Pone todos los valores dentro de los rangos de esa matriz en cero
```C
void setZeros(pixel **m, int width, int height){
    for (int i = 0; i < height; i++){
        for (int j = 0; j < width; j++){
            m[i][j].b = 0;
            m[i][j].g = 0;
            m[i][j].r = 0;      
        }
    }
}
```
Inserta la matriz de la imagen en el centro de la matriz llena

```C
void setCenter(pixel **p, pixel **m,int width, int height, int padding){
    for (int i = padding/2; i < height - padding/2; i++){
        for (int j = padding/2; j < width - padding/2; j++){
            p[i][j] = m[i - padding/2][j - padding/2];
        }
    }
}
```
Para lograr el efecto es necesario aumentar la matriz considerando el tamaño de la ventana, en el ejemplo se usa una ventana de 3 x 3 por lo que aumentamos la matriz en uno de cada lado, en total dos, es importante mencionar que la ventana siempre es impar (para que pueda centrarse en un pixel) y el aumento a la matriz original es par.
Código implementado en C
```C
void convolution(pixel **m, pixel **p, int width, int height, int widthC, int heightC){

    for (int i = 0; i < height; i++){
        for (int j = 0; j < width; j++){
            unsigned int value = 0;
            for (int x = 0; x < heightC; x++){
                for (int y = 0; y < widthC; y++){
                    value += p[i + x][j + y].b;             
                }
            }
            m[i][j].b = value/(heightC*widthC);
            m[i][j].g = value/(heightC*widthC);
            m[i][j].r = value/(heightC*widthC);
        }
    }
}
```
La función `convolution(pixel **m, pixel **p, int width, int height, int widthC, int heightC)` realiza esta operación con una imagen agradada llamada padding a la que es una matriz llena de ceros en la que se agrega en el centro la matriz con los datos de la imagen original. Primero recorremos los valores de cada bit, al ser escala de grises cada valor de r,g,b es el mismo, por lo que no es necesario leer todos, sólo obtener el promedio y asignarlo a cada parte
Una vez teniendo la convolución lista reciclamos parte del código de la Actividad 2.1 para invertir en eje horizontal
```C
void changeHorizontal(pixel **m, int width, int height){
    pixel * array;
    array = (pixel*)malloc(sizeof(pixel)*width);

    for (int i = 0; i < height; i++){
        for (int j = 0; j < width; j++){
            array[j] = m[i][j];
        }

        for (int j = 0; j < width; j++){
            m[i][j] = array[width - j - 1];
        }   
    }

    free(array);
}
```
Para generar los 20 archivos se utiliza un arreglo de archivos asignando un nombre diferente.
Abre y/o crea los archivos necesarios
```C
    FILE *image, *imagesResult[N];
    image = fopen("sample2.bmp","rb");
    for(int i = 0; i < N; i++){
        char filename[20];
        sprintf(filename, "%d-image.bmp", i + 1);
        imagesResult[i] = fopen(filename,"wb");
    }
```
Cierra los archivos
```C
    fclose(image);
    for (int i = 0; i < N; i++){
        fclose(imagesResult[i]);
    }
```
Se utiliza un mecanismo similar con `fclose()` para cerrar los archivos. Para las pruebas usando la directiva sections section de OpenMP para que cada hilo genere una imagen diferente con un blur diferente.

## Paralelismo

Para realizar las 20 imágenes necesarias creamos 20 hilos y 20 secciones dentro de la directiva `#pragma omp parallel` para que cada una creara una imagen con el blur y operaciones necesarias

Codigo de OpenMP
```C
    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section  //01      
                (void)blurring(pixels, imagesResult[0], width, height, 0);
            #pragma omp section  //02 
                (void)blurring(pixels, imagesResult[1], width, height, 4);           
            #pragma omp section  //03
                (void)blurring(pixels, imagesResult[2], width, height, 8);
            #pragma omp section  //04
                (void)blurring(pixels, imagesResult[3], width, height, 12);
            #pragma omp section  //05
                (void)blurring(pixels, imagesResult[4], width, height, 16);
            #pragma omp section  //06
                (void)blurring(pixels, imagesResult[5], width, height, 20);
            #pragma omp section  //07
                (void)blurring(pixels, imagesResult[6], width, height, 24);
            #pragma omp section  //08
                (void)blurring(pixels, imagesResult[7], width, height, 28);
            #pragma omp section  //09
                (void)blurring(pixels, imagesResult[8], width, height, 32);
            #pragma omp section  //10
                (void)blurring(pixels, imagesResult[9], width, height, 36);
            #pragma omp section  //11     
                (void)mirrorBlurring(pixels, imagesResult[10], width, height, 0);               
            #pragma omp section  //12 
                (void)mirrorBlurring(pixels, imagesResult[11], width, height, 4);
            #pragma omp section  //13
                (void)mirrorBlurring(pixels, imagesResult[12], width, height, 8);
            #pragma omp section  //14
                (void)mirrorBlurring(pixels, imagesResult[13], width, height, 12);
            #pragma omp section  //15
                (void)mirrorBlurring(pixels, imagesResult[14], width, height, 16);
            #pragma omp section  //16
                (void)mirrorBlurring(pixels, imagesResult[15], width, height, 20);
            #pragma omp section  //17
                (void)mirrorBlurring(pixels, imagesResult[16], width, height, 24);
            #pragma omp section  //18
                (void)mirrorBlurring(pixels, imagesResult[17], width, height, 28);
            #pragma omp section  //19
                (void)mirrorBlurring(pixels, imagesResult[18], width, height, 32);
            #pragma omp section  //20
                (void)mirrorBlurring(pixels, imagesResult[19], width, height, 36);
        }
    }
```
La función `mirrorBlurring(pixels, imagesResult[19], width, height, padding)` y `blurring(pixels, imagesResult[1], width, height, padding)` se encargan de realizar crear las variables necesarias y hacer las operaciones.

```C
void blurring(pixel **original, FILE *result, int width, int height, int padding){
    if(padding > 0){
        pixel **m = copyMatrix(original, width, height);
        int widthP = width + padding;
        int heightP = height + padding;

        int widthC = padding + 1;
        int heightC = padding + 1;


        pixel **paddedMatrix = createPadding(m, widthP, heightP, padding);
        convolution(m, paddedMatrix, width, height, widthC, heightC);
        
        free(paddedMatrix);
        
        writeImage(m, width, height, result);
        free(m);
    }
    else{
        pixel **m = copyMatrix(original, width, height);
        writeImage(m, width, height, result);  
        free(m);     
    }
}

void mirrorBlurring(pixel **original, FILE *result, int width, int height, int padding){

    if(padding > 0){
        pixel **m = copyMatrix(original, width, height);

        int widthP = width + padding;
        int heightP = height + padding;

        int widthC = padding + 1;
        int heightC = padding + 1;

        changeHorizontal(m, width, height);

        pixel **paddedMatrix = createPadding(m, widthP, heightP, padding);
        convolution(m, paddedMatrix, width, height, widthC, heightC);
        
        writeImage(m, width, height, result);
        
        free(paddedMatrix);
        free(m);
    }
    else{
        pixel **m = copyMatrix(original, width, height);
        changeHorizontal(m, width, height);
        writeImage(m, width, height, result);
        free(m);
    }    
}
```
