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
