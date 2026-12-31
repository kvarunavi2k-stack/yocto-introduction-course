CC ?= gcc
CFLAGS ?= -Wall -Wextra -fPIC

all: app

libmessage.so: message.c message.h
	$(CC) $(CFLAGS) -shared -o $@ message.c

app: main.c libmessage.so
	$(CC) $(CFLAGS) -o $@ main.c -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f app libmessage.so message.o

.PHONY: all clean
