# 2627_2A_Prog_Systeme_Contal_Malcuit

## 1. 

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
    write_msg(MSG_SHELL);
  }
}
```

## 2. 
Pour la lecture de commande on utilise la fonction "read" ainsi que des "if"

```lecture de commande
#include <time.h>
#include <stdio.h>

#define BUFSIZE 128

char buf[BUFSIZE];

int read_comp(char *msg) { return strncmp(buf, msg, BUFSIZE); }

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

## 3. 
On a déjà codé la sorti du shell avec "exit" dans le code précédent, il nous reste le <ctrl>+d


```Exit
// l'ajout de 
|| ("^D") //ne fonctionne pas pour 


 if (read_comp("exit\n") == 0) {
        write_msg(MSG_EXIT);
        return EXIT_SUCCESS;
```



