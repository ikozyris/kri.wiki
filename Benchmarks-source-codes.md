Benchmark for moving cursor
```c
#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <string.h>

int main() {
  unsigned long pos = 5000000, 
  gapsize =           3000000,
  buffersize = 	      8000000;
	
	char *buffer = (char*)malloc(buffersize);
	bzero(buffer, buffersize);

	unsigned msec = 0, trigger = 1; // 10ms 
	unsigned iterations = 0;
	clock_t before = clock();
	do {
		for (unsigned i = 0; i < pos; ++i)
			buffer[i] = buffer[i + gapsize];
	if (buffer[0] != 0) {
		perror("wtf");
	}
		clock_t difference = clock() - before;
		msec = difference * 1000 / CLOCKS_PER_SEC;
		iterations++;
	} while (msec < trigger);
	printf("Time taken %u,%03u seconds (%u iterations)\n",
  			msec/1000, msec%1000, iterations);


	bzero(buffer, buffersize);
	msec = 0;
	iterations = 0;
	before = clock();
	do {
		for (unsigned i = buffersize-1; i >= pos + gapsize; --i)
			buffer[i] = buffer[i - gapsize];

		clock_t difference = clock() - before;
		msec = difference * 1000 / CLOCKS_PER_SEC;
		iterations++;
	} while (msec < trigger);
	printf("Time taken %u,%03u seconds (%u iterations)\n",
  			msec/1000, msec%1000, iterations);
	free(buffer); //*/


	char buff[16];
	strcpy(buff, "hello!__");
	printf(" %.8s \thello!__\n\n", buff);
	buffersize=16;
	gapsize=2;
	pos=0;
	unsigned gap_start=6, gap_end=7;
	for (unsigned i = gap_end; i >= pos + gapsize; --i) { //left
		buff[i] = buff[i - gapsize];
	}
	printf(" %.8s \thehello!\n\n", buff);
	gap_start=0; gap_end=1; pos = 7;
	for (unsigned i = gap_start; i < pos; ++i) { //right
		buff[i] = buff[i + gapsize];
		printf("%.8s %u\n", buff, i);
	}
	printf(" %.8s \thello!o!\n", buff);
}
```