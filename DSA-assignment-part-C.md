Its late night and i forgot to upload my codes

1.Implement basic operations like insertion, deletion, and traversal in a linked list
code

          #include <stdio.h>
          #include <stdlib.h>

          struct Node {
                    int data;
                    struct Node* next;
          };

          void insertAtBeginning(struct Node** head, int newData) {
                    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
                    if (newNode == NULL) {
                              printf("Memory allocation failed.\n");
                              return;
                    }
                    newNode->data = newData;
                    newNode->next = *head;
                    *head = newNode;
          }

          void deleteNode(struct Node** head, int key) {
                    struct Node* temp = *head;
                    struct Node* prev = NULL;
                    if (temp != NULL && temp->data == key) {
                              *head = temp->next;
                              free(temp);
                              return;
                    }
                    while (temp != NULL && temp->data != key) {
                              prev = temp;
                              temp = temp->next;
                    }
                    if (temp == NULL) {
                              printf("Key not found in the linked list.\n");
                              return;
                    }
                    prev->next = temp->next;
                    free(temp);
          }

          void printList(struct Node* node) {
                    while (node != NULL) {
                              printf("%d ", node->data);
                              node = node->next;
                    }
                    printf("\n");
          }

          int main() {
                    struct Node* head = NULL;
                    insertAtBeginning(&head, 10);
                    insertAtBeginning(&head, 20);
                    insertAtBeginning(&head, 30);
                    printf("Linked list after insertion: ");
                    printList(head);
                    deleteNode(&head, 20);
                    printf("Linked list after deletion: ");
                    printList(head);
                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/f326040f-3890-48ef-9165-7e56279c44fb)

2.Implement basic stack operations like push, pop, display and peek
code

          #include <stdio.h>
          #include <stdlib.h>
          #define MAX_SIZE 100

          typedef struct {
                    int items[MAX_SIZE];
                    int top;
          } Stack;

          void initialize(Stack *stack) {
                    stack->top = -1;
          }

          int isEmpty(Stack *stack) {
                    return (stack->top == -1);
          }

          int isFull(Stack *stack) {
                    return (stack->top == MAX_SIZE - 1);
          }

          void push(Stack *stack, int value) {
                    if (isFull(stack)) {
                              printf("Stack overflow\n");
                              return;
                    }
                    stack->items[++stack->top] = value;
          }

          int pop(Stack *stack) {
                    if (isEmpty(stack)) {
                              printf("Stack underflow\n");
                              return -1;
                    }
                    return stack->items[stack->top--];
          }

          void display(Stack *stack) {
                    if (isEmpty(stack)) {
                              printf("Stack is empty\n");
                              return;
                    }
                    printf("Stack elements:\n");
                    for (int i = stack->top; i >= 0; --i) {
                              printf("%d\n", stack->items[i]);
                    }
          }

          int peek(Stack *stack) {
                    if (isEmpty(stack)) {
                              printf("Stack is empty\n");
                              return -1;
                    }
                    return stack->items[stack->top];
          }

          int main() {
                    Stack stack;
                    initialize(&stack);
                    push(&stack, 10);
                    push(&stack, 20);
                    push(&stack, 30);
                    display(&stack);
                    printf("Top element: %d\n", peek(&stack));
                    printf("Popped element: %d\n", pop(&stack));
                    printf("Popped element: %d\n", pop(&stack));
                    display(&stack);
                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/47ece789-a495-4e23-bc38-ce1c347556f6)

3.Implement basic queue operations like enqueue and dequeue and display
code

          #include <stdio.h>
          #include <stdlib.h>
          #define MAX_SIZE 100

          typedef struct {
                    int items[MAX_SIZE];
                    int front;
                    int rear;
          } Queue;

          void initialize(Queue *queue) {
                    queue->front = -1;
                    queue->rear = -1;
          }

          int isEmpty(Queue *queue) {
                    return (queue->front == -1 && queue->rear == -1);
          }

          int isFull(Queue *queue) {
                    return (queue->rear == MAX_SIZE - 1);
          }

          void enqueue(Queue *queue, int value) {
                    if (isFull(queue)) {
                              printf("Queue is full\n");
                              return;
                    }
                    if (isEmpty(queue)) {
                              queue->front = queue->rear = 0;
                    } else {
                              queue->rear++;
                    }
                    queue->items[queue->rear] = value;
          }

          int dequeue(Queue *queue) {
                    if (isEmpty(queue)) {
                              printf("Queue is empty\n");
                              return -1;
                    }
                    int removedItem = queue->items[queue->front];
                    if (queue->front == queue->rear) {
                              queue->front = queue->rear = -1;
                    } else {
                              queue->front++;
                    }
                    return removedItem;
          }

          void display(Queue *queue) {
                    if (isEmpty(queue)) {
                              printf("Queue is empty\n");
                              return;
                    }
                    printf("Queue elements:\n");
                    for (int i = queue->front; i <= queue->rear; ++i) {
                              printf("%d\n", queue->items[i]);
                    }
          }

          int main() {
                    Queue queue;
                    initialize(&queue);
                    enqueue(&queue, 10);
                    enqueue(&queue, 20);
                    enqueue(&queue, 30);
                    display(&queue);
                    printf("Dequeued element: %d\n", dequeue(&queue));
                    printf("Dequeued element: %d\n", dequeue(&queue));
                    display(&queue);

                    return 0;
          }

output

![image](https://github.com/RoystonV/DSA_035_129/assets/52060176/e11f685b-8f2d-41b8-9ce1-99f283a3f227)
