## Sample

Sample code: `sample.c`

```c
#include <stdio.h>
#include <aln.h>

int main(int argc, char *argv[])
{
	ALN *aln;

	aln = aln_new(2, 1, 10, 0);
	aln_draw_all(aln);

	printf("%02d %02d\n", aln_get_number(aln, 0), aln_get_number(aln, 1));

	aln_free(aln);
	return 0;
}
```

Build and run:

* Install the `aln` library by referring to the [[Install]] document.
* Build with `pkg-config` tool.

```sh
gcc -c sample.c `pkg-config --cflags --libs aln` -o sample
./sample
08 10
```

