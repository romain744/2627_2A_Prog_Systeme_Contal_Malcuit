# 2627_2A_Prog_Systeme_Contal_Malcuit

### 1. Affichage d’un message d’accueil, suivi d’un prompt simple. Par exemple :

Pour afficher le message d'acceuil, on utilise la fonction "write"

```message d'acceuil
#include <stdio.h>

#define MSG_USAGE "Usage : enseash arg1\n -h for help\n"
#define MSG_SHELL "enseash : "

int write_msg(char *msg) {
  write(STDOUT_FILENO, msg, strlen(msg));
  return EXIT_SUCCESS;
}


int main(int argc, char *argv[]) {
  while (1) {
    ...
    write_msg(MSG_SHELL);
    ...
  }
}
```

### 2. Exécution de la commande saisie et retour au prompt (REPL : read–eval–print loop) :

Pour la lecture de commande on utilise la fonction "read" ainsi que des "if"

```lecture de commande
#include <time.h>
#include <stdio.h>

#define MSG_EXIT "Bye bye...\n"
#define MSG_HELP "HELP\n"

#define BUFSIZE 128

char buf[BUFSIZE];

int read_comp(char *msg) { return strncmp(buf, msg, BUFSIZE); }

...

int main(int argc, char *argv[]) {
...
 
  if (read(STDIN_FILENO, buf, BUFSIZE) == -1) {
        exit(EXIT_FAILURE);
      }
  if (read_comp("exit\n") == 0) {
        write_msg(MSG_EXIT);
        return EXIT_SUCCESS;
  } else if (read_comp("\n") == 0) {
        write_msg(MSG_HELP);
  } else if (read_comp("date\n") ==0){
        time_t t = time(NULL);
        if (strftime(buf, BUFSIZE, "%d/%m/%Y %H:%M:%S", localtime(t)) > 0) {
          printf("Date : %s\n", buf);
    }
  }
  return EXIT_SUCCESS;
}

    
```

### 3. Gestion de la sortie du shell avec la commande “exit”

deja au dessus
<!--On a déjà codé la sorti du shell avec "exit" dans le code précédent, il nous reste le <ctrl>+d


```Exit
// l'ajout de 
|| ("^D") //ne fonctionne pas pour 


 if (read_comp("exit\n") == 0) {
        write_msg(MSG_EXIT);
        return EXIT_SUCCESS;
```
-->


### 4. Affichage du code de retour (ou du signal) de la commande précédente dans le prompt



affichage de la commande précédente (pas fait je crois)

### 5. Mesure du temps d’exécution de la commande en utilisant l’appel clock_gettime :


Récuperation du temps d'execution

```
int get_time(time_t *time) {
  struct timespec ts;

  if (clock_gettime(CLOCK_REALTIME, &ts) == -1) {
    perror("clock_gettime\n");
    return EXIT_FAILURE;
  }
  *time = ts.tv_nsec;
  return EXIT_SUCCESS;
}


int main(void){
  ...

      else {
      time_t start, finish;

      get_time(&start);
      int status = exec_prog(buf);
      get_time(&finish);

      if (WIFEXITED(status)) {
        char status_c[16], exit_msg[BUFSIZE] = MSG_TERM_CODE;

        sprintf(status_c, "%d", WEXITSTATUS(status));
        strcat(exit_msg, status_c);

        strcat(exit_msg, " in ");
        sprintf(status_c, "%ld", (finish - start) / 1000000);
        strcat(exit_msg, status_c);
        strcat(exit_msg, "ms\n");

        write_msg(exit_msg);
      }
    }
```


### 6. Exécution d’une commande complexe (avec arguments) ;

On a premièrement utilisé un chemin par defaut (\user\bin)
```
int exec_prog() {
  // Concaténation du chemin
  char path[128] = DEFAULT_BIN_PATH;

  int i = 0;
  char *p = strtok(buf, " \n");
  char *args[128];

  while (p != NULL) {
    args[i] = p;
    p = strtok(NULL, " \n");
    i++;
  }
  strcat(path, args[0]);
```


En utilisant l'ensemble de notre environnement (plus de default path)

``` int exec_prog(char *buf) {
  // Création du child qui va lancer l'execution
  int status, pid = fork();
  if (pid != 0) {
    wait(&status);

  } else {
    int i = 0;
    char *p = strtok(buf, " \n");
    char *args[128] = {NULL};

    while (p != NULL) {
      args[i] = p;
      p = strtok(NULL, " \n");
      i++;
    }
    execvp(args[0], args); // execvp permet de chercher de lui même dans $PATH
    exit(EXIT_FAILURE);
  }
  ```
On doit vider notre buffer entre chaque commande
  ```
int main(void){
    write_msg(MSG_WELCOME);
    while (1) {
    char buf[BUFSIZE] = {};
    ...}
}
```


### 7. Gestion des redirections vers stdin et stdout avec ‘<’ et ‘>’ ;

```


```
