stat 구조체는 다음과 같은 형태를 갖는다.

```c
struct stat {
  dev_t     st_dev;         /* 파일의 장치 번호 */
  ino_t     st_ino;         /* inode 값 */
  mode_t    st_mode;        /* 파일 권한 및 종류 */
  nlink_t   st_nlink;       /* 링크 갯수 */
  uid_t     st_uid;         /* UID */
  gid_t     st_gid;         /* GID */
  dev_t     st_rdev;        /* 디바이스 id */
  off_t     st_size;        /* 파일 사이즈, 바이트 단위 */
  blksize_t st_blksize;     /* 블록 사이즈 */
  blkcnt_t  st_blocks;      /* 디스크 블록 갯수 */
  time_t st_atime;          /* 마지막 접근 시각 */
  time_t st_mtime:          /* 마지막 수정 시각 */
  time_t st_ctime;          /* 마지막 상태 변경 시각 */
}
```

파일 종류에는 다음 7가지가 있다.
1. 정규파일
2. 디렉토리
3. 블록 특수 파일
4. 문자 특수 파일
5. FIFO
6. 소켓
7. 심볼릭 링크