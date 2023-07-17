#include <stdio.h>


#include <stdlib.h>




// Structure for a node in the binary search tree



struct Node


 {


    int data;


    struct Node* left;



    struct Node* right;


};


// Function to create a new node


struct Node* createNode(int data) 

{


    struct Node

* newNode = (struct Node*)malloc(sizeof(struct Node));


    newNode->data = data;


    newNode->left = NULL;


    newNode->right = NULL;


    return newNode;


}



// Function to insert a node into the binary search tree


struct Node* insert(struct Node* root, int data)

 {






    if (root == NULL)


        return createNode(data);



    if (data < root->data)


        root->left = insert(root->left, data);


    else if (data > root->data)


        root->right = insert(root->right, data);



    return root;


}

// Function to perform in-order traversal of the binary search tree and write to file


void inOrderTraversal(struct Node* root, FILE* file)

 {

    if (root != NULL)

 {

        inOrderTraversal(root->left, file);


        fprintf(file, "%d ", root->data);


        inOrderTraversal(root->right, file);


    }


}



// Function to perform pre-order traversal of the binary search tree and write to file


void preOrderTraversal(struct Node* root, FILE* file)

 {
    if (root != NULL)

 {
       

 fprintf(file, "%d ", root->data);


        preOrderTraversal(root->left, file);



        preOrderTraversal(root->right, file);


    }


}

// Function to perform post-order traversal of the binary search tree and write to file


void postOrderTraversal(struct Node* root, FILE* file)


 {


    if (root != NULL)

 {
        postOrderTraversal(root->left, file);


        postOrderTraversal(root->right, file);


        fprintf(file, "%d ", root->data);



    }


}


int main()

 {


    FILE* inputFile = fopen("khushi.txt", "r");


    FILE* inOrderFile = fopen("in_order.txt", "w");


    FILE* preOrderFile = fopen("pre_order.txt", "w");


    FILE* postOrderFile = fopen("post_order.txt", "w");



    if (inputFile == NULL || inOrderFile == NULL || preOrderFile == NULL || postOrderFile == NULL)

 {


        printf("Error opening files!\n");


        return 1;




    }

    struct Node* root = NULL;


    int data;



    // Reading input numbers from file and inserting into the BST


    while (fscanf(inputFile, "%d", &data) != EOF)

 {


        root = insert(root, data);


    }

    // Performing traversals and writing to respective files


    inOrderTraversal(root, inOrderFile);


    preOrderTraversal(root, preOrderFile);


    postOrderTraversal(root, postOrderFile);



    printf("Traversals have been written to separate files successfully.\n");



    // Closing files



    fclose(inputFile);

    fclose(inOrderFile);


    fclose(preOrderFile);



    fclose(postOrderFile);



    return 0;


}



#include <stdio.h>

#include <stdlib.h>

#define SIZE 40


struct queue
 {

  int items[SIZE];

  int front;

  int rear;

};


struct queue* createQueue();

void enqueue(struct queue* q, int);

int dequeue(struct queue* q);

void display(struct queue* q);

int isEmpty(struct queue* q);

void printQueue(struct queue* q);


struct node

 {

  int vertex;

  struct node* next;

};

struct node* createNode(int);

struct Graph {

  int numVertices;

  struct node** adjLists;

  int* visited;

};


// BFS algorithm

void bfs(struct Graph* graph, int startVertex) {

  struct queue* q = createQueue();

  graph->visited[startVertex] = 1;


  enqueue(q, startVertex);





  while (!isEmpty(q)) {

    printQueue(q);

    int currentVertex = dequeue(q);

    printf("Visited %d\n", currentVertex);

    struct node* temp = graph->adjLists[currentVertex];

    while (temp) {


      int adjVertex = temp->vertex;

      if (graph->visited[adjVertex] == 0) {


        graph->visited[adjVertex] = 1;

        enqueue(q, adjVertex);

      }

      temp = temp->next;

    }

  }

}



// Creating a node

struct node* createNode(int v) {

  struct node* newNode = malloc(sizeof(struct node));

  newNode->vertex = v;

  newNode->next = NULL;


  return newNode;

}


// Creating a graph

struct Graph* createGraph(int vertices) {

  struct Graph* graph = malloc(sizeof(struct Graph));

  graph->numVertices = vertices;


  graph->adjLists = malloc(vertices * sizeof(struct node*));

  graph->visited = malloc(vertices * sizeof(int));

  int i;

  for (i = 0; i < vertices; i++) {

    graph->adjLists[i] = NULL;

    graph->visited[i] = 0;

  }

  return graph;

}

// Add edge

void addEdge(struct Graph* graph, int src, int dest) {


  // Add edge from src to dest

  struct node* newNode = createNod
e(dest);

  newNode->next = graph->adjLists[src];

  graph->adjLists[src] = newNode;

  // Add edge from dest to src

  newNode = createNode(src);

  newNode->next = graph->adjLists[dest];

  graph->adjLists[dest] = newNode;

}


// Create a queue

struct queue* createQueue() {

  struct queue* q = malloc(sizeof(struct queue));

  q->front = -1;

  q->rear = -1;

  return q;

}


// Check if the queue is empty

int isEmpty(struct queue* q) {

  if (q->rear == -1)

    return 1;


  else

    return 0;
}



// Adding elements into queue

void enqueue(struct queue* q, int value) {

  if (q->rear == SIZE - 1)

    printf("\nQueue is Full!!");

  else {

    if (q->front == -1)

      q->front = 0;

    q->rear++;

    q->items[q->rear] = value;

  }

}

// Removing elements from queue

int dequeue(struct queue* q) {

  int item;

  if (isEmpty(q)) {

    printf("Queue is empty");

    item = -1;

  } else {

    item = q->items[q->front];

    q->front++;

    if (q->front > q->rear) {

      printf("Resetting queue ");

      q->front = q->rear = -1;

    }

  }

  return item;

}

// Print the queue

void printQueue(struct queue* q) {

  int i = q->front;

  if (isEmpty(q)) {

    printf("Queue is empty");

  } else {

    printf("\nQueue contains \n");

    for (i = q->front; i < q->rear + 1; i++) {

      printf("%d ", q->items[i]);

    }

  }

}

int main() {

  struct Graph* graph = createGraph(6);

  addEdge(graph, 0, 1);

  addEdge(graph, 0, 2);

  addEdge(graph, 1, 2);

  addEdge(graph, 1, 4);

  addEdge(graph, 1, 3);

  addEdge(graph, 2, 4);

  addEdge(graph, 3, 4);


  bfs(graph, 0);



  return 0;


}




#include <stdio.h>


#include <stdlib.h>




#define MAX_VERTICES 100



// Structure to represent the graph


struct Graph


{


    int numVertices;


    int** adjacencyMatrix;



    int** incidenceMatrix;


    int* visited;


};


// Function to create a 


graph with a given number of vertices


struct Graph* createGraph(int vertices) {


    struct Graph* graph = (struct Graph*)malloc(sizeof(struct Graph));



    graph->numVertices = vertices;



    // Allocate memory for the adjacency matrix


    graph->adjacencyMatrix = (int*)malloc(vertices * sizeof(int));


    int i, j;


    for (i = 0; i < vertices; i++) {


        graph->adjacencyMatrix[i] = (int*)malloc(vertices * sizeof(int));


        for (j = 0; j < vertices; j++) {


            graph->adjacencyMatrix[i][j] = 0; // Initialize all values to 0


        }


    }


    // Allocate memory for the incidence matrix

    graph->incidenceMatrix = (int*)malloc(vertices * sizeof(int));

    for (i = 0; i < vertices; i++) {

        graph->incidenceMatrix[i] = (int*)malloc(vertices * sizeof(int));

        for (j = 0; j < vertices; j++) {

            graph->incidenceMatrix[i][j] = 0; // Initialize all values to 0

        }

    }


    // Allocate memory for the visited array

    graph->visited = (int*)malloc(vertices * sizeof(int));

    for (i = 0; i < vertices; i++) {

        graph->visited[i] = 0; // Initialize all values to 0

    }


    return graph;

}

// Function to add an edge to the graph

void addEdge(struct Graph* graph, int src, int dest) {

    graph->adjacencyMatrix[src][dest] = 1; // Set the edge from source to destination

    graph->adjacencyMatrix[dest][src] = 1; // Set the edge from destination to source


    int i;

    for (i = 0; i < graph->numVertices; i++) {

        if (i == src || i == dest) {

            graph->incidenceMatrix[i][src] = 1; // Set the incidence from vertex to source

            graph->incidenceMatrix[i][dest] = 1; // Set the incidence from vertex to destination

        } else {

            graph->incidenceMatrix[i][src] = 0; // Set the incidence to 0 for other vertices

            graph->incidenceMatrix[i][dest] = 0; // Set the incidence to 0 for other vertices

        }

    }

}

// Function to print the adjacency matrix

void printAdjacencyMatrix(struct Graph* graph,FILE *fp1) {

    fprintf(fp1,"Adjacency Matrix:\n");

    int i, j;

    for (i = 0; i < graph->numVertices; i++) {

        for (j = 0; j < graph->numVertices; j++) {

            fprintf(fp1,"%d ", graph->adjacencyMatrix[i][j]);

        }

        fprintf(fp1,"\n");

    }

}


// Function to print the incidence matrix

void printIncidenceMatrix(struct Graph* graph,FILE *fp1) {

    fprintf(fp1,"Incidence Matrix:\n");

    int i, j;

    for (i = 0; i < graph->numVertices; i++) {

        for (j = 0; j < graph->numVertices; j++) {

            fprintf(fp1,"%d ", graph->incidenceMatrix[i][j]);

        }

        fprintf(fp1,"\n");

    }

}

// Function to deallocate memory allocated for the graph

void destroyGraph(struct Graph* graph)

{

    if (graph)

        {

        if (graph->adjacencyMatrix)

        {

            int i;

            for (i = 0; i < graph->numVertices; i++)

            {

                free(grap

h->adjacencyMatrix[i]);

            }

            free(graph->adjacencyMatrix);

        }

        if (graph->incidenceMatrix)

        {

            in
t i;
            for (i = 0; i < graph->numVertices; i++)

            {

                free(graph->incidenceMatrix[i]);

            }

            free(graph->incidenceMatrix);

        }

        if (graph->visited)

        {


            free(graph->visited);

        }

        free(graph);

    }

}

// Breadth-First Search

void BFS(struct Graph* graph, int startVertex,FILE *fp1)

{

    int queue[MAX_VERTICES];

    int front = 0, rear = 0;



    // Mark the start vertex as visited and enqueue it

    graph->visited[startVertex] = 1;

    queue[rear++] = startVertex;

    fprintf(fp1,"BFS Traversal: ");

    while (front < rear)
    {
        int currentVertex = queue[front++];

        fprintf(fp1,"%d ", currentVertex);


        // Enqueue all adjacent vertices of the current vertex

        int i;

        for (i = 0; i < graph->numVertices; i++)

        {

            if (graph->adjacencyMatrix[currentVertex][i] == 1 && graph->visited[i] == 0)

             {

                graph->visited[i] = 1;

                queue[rear++] = i;

            }


        }

    }


    fprintf(fp1,"\n");

}


// Depth-First Search (Helper function)

void DFSUtil(struct Graph* graph, int vertex,FILE *fp1)


{

    // Mark the current vertex as visited

    graph->visited[vertex] = 1;

    fprintf(fp1,"%d ", vertex);


    // Recursively visit all the adjacent vertices of the current vertex

    int i;

    for (i = 0; i < graph->numVertices; i++)


    {

        if (graph->adjacencyMatrix[vertex][i] == 1 && graph->visited[i] == 0)

         {

            DFSUtil(graph, i,fp1);

        }

    }

}


// Depth-First Search

void DFS(struct Graph* graph, int startVertex,FILE *fp1)

{

    fprintf(fp1,"DFS Traversal: ");

    DFSUtil(graph, startVertex,fp1);

    fprintf(fp1,"\n");

}

int main()

{

     FILE *fp=fopen("khu.txt","r");

     FILE *fp1=fopen("oooo.txt","w");


    int numVertices, numEdges;

    fscanf(fp,"%d%d", &numVertices,&numEdges);

    struct Graph* graph = createGraph(numVertices);


    int i;

    for (i = 0; i < numEdges; i++)

    {

        int src, dest;

        printf("Enter the source and destination vertices for edge %d: ", i + 1);

        scanf("%d%d", &src, &dest);

        addEdge(graph, src, dest);

    }

    printAdjacencyMatrix(graph,fp1);

    printf("\n");


    printIncidenceMatrix(graph,fp1);

    int startVertex;

    printf("Enter the start vertex for traversal: ");

    scanf("%d", &startVertex);

    BFS(graph, startVertex,fp1);

    DFS(graph, startVertex,fp1);

    destroyGraph(graph);


    return 0;

}


linaer probing 

#include <stdio.h>

#include <string.h>



#define SIZE 10


typedef struct {

    int key;

    char value[50];

} HashEntry;


HashEntry hashTable[SIZE];


void initializeHashTable() {

    for (int i = 0; i < SIZE; i++) {

        hashTable[i].key = -1;

        strcpy(hashTable[i].value, "");

    }

}


int hashFunction(int key) {

    return key % SIZE;

}


void insert(int key, const char* value) {

    int hashIndex = hashFunction(key);



    while (hashTable[hashIndex].key != -1) {

        hashIndex = (hashIndex + 1) % SIZE; // Move to the next index using linear probing

    }


    hashTable[hashIndex].key = key;

    strcpy(hashTable[hashIndex].value, value);

}



const char* search(int key) {

    int hashIndex = hashFunction(key);


    while (hashTable[hashIndex].key != -1) {

        if (hashTable[hashIndex].key == key) {

            return hashTable[hashIndex].value;

        }

        hashIndex = (hashIndex + 1) % SIZE; // Mov

e to the next index using linear probing

    }

    return NULL; // Key not found

}

int main() {

    initializeHashTable();


    insert(5, "Value 1");

    insert(15, "Value 2");


    insert(25, "Value 3");

    printf("Search result for key 15: %s\n", search(15));

    printf("Search result for key 25: %s\n", search(25));

    printf("Search result for key 35: %s\n", search(35));


    return 0;
}



quadratic probing 

#include <stdio.h>

#include <string.h>


#define SIZE 10


typedef struct {

    int key;

    char value[50];


} HashEntry;

HashEntry hashTable[SIZE];


void initializeHashTable() {

    for (int i = 0; i < SIZE; i++) {

        hashTable[i].key = -1;

        strcpy(hashTable[i].value, "");

    }

}


int hashFunction(int key) {

    return key % SIZE;

}

void insert(int key, const char* value) {

    int hashIndex = hashFunction(key);

    int i = 1;

    while (hashTable[hashIndex].key != -1) {

        hashIndex = (hashIndex + i * i) % SIZE; // Move to the next index using quadratic probing

        i++;

    }

    hashTable[hashIndex].key = key;

    strcpy(hashTable[hashIndex].value, value);

}

const char* search(int key) {

    int hashIndex = hashFunction(key);

    int i = 1;

    while (hashTable[hashIndex].key != -1) {

        if (hashTable[hashIndex].key == key) {

            return hashTable[hashIndex].value;

        }
        hashIndex = (hashIndex + i * i) % SIZE; // Move to the next index using quadratic probing

        i++;
    }

    return NULL; // Key not found
}

int main() {

    initializeHashTable();


    insert(5, "Value 1");

    insert(15, "Value 2");

    insert(25, "Value 3");


    printf("Search result for key 15: %s\n", search(15));

    printf("Search result for key 25: %s\n", search(25));

    printf("Search result for key 35: %s\n", search(35));

    return 0;

}

double hashing

#include <stdio.h>

#include <string.h>


#define SIZE 10


typedef struct {

    int key;

    char value[50];

} HashEntry;


HashEntry hashTable[SIZE];


void initializeHashTable() {

    for (int i = 0; i < SIZE; i++) {

        hashTable[i].key = -1;

        strcpy(hashTable[i].value, "");

    }

}

int hashFunction1(int key) {

    return key % SIZE;

}

int hashFunction2(int key) {

    // Choose a secondary hash function that evaluates to a non-zero value

    // and is relatively prime to the size of the hash table (SIZE).

    // For simplicity, we'll use a simple linear probing as the secondary hash function.

    return 7 - (key % 7);

}

void insert(int key, const char* value) {

    int hashIndex = hashFunction1(key);

    int stepSize = hashFunction2(key);

    int i = 0;

    while (hashTable[hashIndex].key != -1) {

        hashIndex = (hashIndex + i * stepSize) % SIZE; // Move to the next index using double hashing

        i++;

    }

    hashTable[hashIndex].key = key;

    strcpy(hashTable[hashIndex].value, value);

}

const char* search(int key) {

    int hashIndex = hashFunction1(key);

    int stepSize = hashFunction2(key);

    int i = 0;

    while (hashTable[hashIndex].key != -1) {

        if (hashTable[hashIndex].key == key) {

            return hashTable[hashIndex].value;

        }
        hashIndex = (hashIndex + i * stepSize) % SIZE; // Move to the next index using double hashing

        i++;
    }

    return NULL; // Key not found
}

int main() {

    initializeHashTable();

    insert(5, "Value 1");

    insert(15, "Value 2");

    insert(25, "Value 3");

    printf("Search result for key 15: %s\n", search(15));

    printf("Search result for key 25: %s\n", search(25));

    printf("Search result for key 35: %s\n", search(35));


    return 0;

}


