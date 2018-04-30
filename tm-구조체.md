## tm 구조체

tm 구조체는 시간과 관련된 정보를 담은 구조체로 년, 월, 일 , 시 ,분, 초 등의 시간 관련 정보를 담고 있다.

구조체에 대한 자세한 내용은 아래와 같다.

```c
struct tm{
    int    tm_sec    /* seconds [0,61] 		           */
    int    tm_min    /* minutes [0,59]               	   */
    int    tm_hour   /* hour [0,23]   		           */
    int    tm_mday   /* day of month [1,31]  		   */
    int    tm_mon    /* month of year [0,11] 		   */
    int    tm_year   /* years since 1900     		   */
    int    tm_wday   /* day of week [0,6] (Sunday = 0)     */
    int    tm_yday   /* day of year [0,365] 		   */
    int    tm_isdst  /* daylight savings flag		   */
}
```



