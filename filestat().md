```c
#include <sys/stat.h>

int stat(const char *restrict pathname, struct stat *restrict buf);
int fstat(int fd, struct stat *buf);
int lstat(const char *restrict pathname, struct stat *restrict buf);
```

`stat()` 함수는 **pathname**에 대한 정보를 구조체에 담아 돌려준다.
`fstat()` 함수는 파일 디스크립터 **fd**에 대한 정보를 돌려준다.
`lstat()` 함수는 심볼릭 링크가 가리키는 파일에 대한 정보를 돌려준다.