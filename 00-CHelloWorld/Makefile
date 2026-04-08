CC = gcc-15
CFLAGS = -std=c23

hello: hello.c
	$(CC) $(CFLAGS) hello.c -o hello

.PHONY: all run clean
all: hello

run: hello
	./hello

output.txt: hello
	./hello > output.txt

clean:
	rm -f hello output.txt
