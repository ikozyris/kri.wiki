Benchmark for moving cursor
```c
#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <string.h>

const unsigned SIZE = 4294966795;

int main() {
	unsigned pos = SIZE, 
	gapsize = 500, 
	buffersize = SIZE+500;

	char *buffer = (char*)malloc(buffersize);
	bzero(buffer, buffersize);

	unsigned msec = 0, trigger = 10; /* 10ms */
	unsigned iterations = 0;
	clock_t before = clock();
	do {
		#pragma omp parallel for private(buffer)
		for (unsigned i = 0; i < pos; ++i)
			buffer[i] = buffer[i + gapsize];

		clock_t difference = clock() - before;
		msec = difference * 1000 / CLOCKS_PER_SEC;
		iterations++;
	} while (msec < trigger);
	printf("Time taken %d seconds %d milliseconds (%d iterations)\n",
  			msec/1000, msec%1000, iterations);


	bzero(buffer, buffersize);
	msec = 0;
	iterations = 0;
	before = clock();
	do {
		//#pragma omp parallel for private(buffer)
		for (unsigned i = buffersize-1; i >= pos + gapsize; --i)
			buffer[i] = buffer[i - gapsize];

		clock_t difference = clock() - before;
		msec = difference * 1000 / CLOCKS_PER_SEC;
		iterations++;
	} while (msec < trigger);
	printf("Time taken %d seconds %d milliseconds (%d iterations)\n",
  			msec/1000, msec%1000, iterations);
	free(buffer);
```