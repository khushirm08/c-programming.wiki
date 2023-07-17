dijkstra's algorithm 

#include <stdio.h>

#include <stdbool.h>

#include <limits.h>


#define SIZE 6


// Function to find the vertex with the minimum distance value, from the set of vertices not yet included in the shortest path tree

int minDistance(int dist[], bool visited[]) {

    int min = INT_MAX, minIndex;

    
    for (int v = 0; v < SIZE; v++) {

        if (visited[v] == false && dist[v] <= min) {

            min = dist[v];

            minIndex = v;

        }

    }

    
    return minIndex;

}

// Function to print the shortest path from source to destination

void printPath(int parent[], int j) {

    if (parent[j] == -1)

        return;

    printPath(parent, parent[j]);

    printf("%d ", j);

}

// Function to print the distance array

void printSolution(int dist[], int parent[], int src) {

    printf("Vertex\t Distance\tPath");
    

    for (int i = 0; i < SIZE; i++) {

        printf("\n%d -> %d \t%d\t%d ", src, i, dist[i], src);

        printPath(parent, i);

    }

}

// Function to implement Dijkstra's algorithm

void dijkstra(int graph[SIZE][SIZE], int src) {

    int dist[SIZE]; // Array to store the shortest distance from source to i

    bool visited[SIZE]; // Array to track visited vertices

    int parent[SIZE]; // Array to store the parent node for each vertex in the shortest path tree

    
    // Initialize all distances as infinite and visited array as false


    for (int i = 0; i < SIZE; i++) {

        dist[i] = INT_MAX;

        visited[i] = false;

        parent[i] = -1;

    }

    
    // Distance of source vertex from itself is always 0

    dist[src] = 0;
    
    // Find shortest path for all vertices

    for (int count = 0; count < SIZE - 1; count++) {

        int u = minDistance(dist, visited);


        
        visited[u] = true;
        
        for (int v = 0; v < SIZE; v++) {

            if (!visited[v] && graph[u][v] && dist[u] != INT_MAX && dist[u] + graph[u][v] < dist[v]) {

                dist[v] = dist[u] + graph[u][v];

                parent[v] = u;

            }


        }

    }
    
    printSolution(dist, parent, src);

}

int main() {

    int graph[SIZE][SIZE] = {

        {0, 4, 0, 0, 0, 0},

        {4, 0, 8, 0, 0, 0},

        {0, 8, 0, 7, 0, 4},

        {0, 0, 7, 0, 9, 14},

        {0, 0, 0, 9, 0, 10},

        {0, 0, 4, 14, 10, 0}

    };
    
    int source = 0; // Source vertex
    
    dijkstra(graph, source);

    return 0;
}
