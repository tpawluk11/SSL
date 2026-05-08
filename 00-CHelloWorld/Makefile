CC = gcc
CFLAGS = -std=c2x -Wall

all: hello

hello: hello.c
	$(CC) $(CFLAGS) -o hello hello.c

run: hello
	./hello

output: hello
	./hello > output.txt

clean:
	rm -f hello hello.exe output.txt
