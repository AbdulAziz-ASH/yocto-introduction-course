CROSS_COMPILE ?= 
CC = $(CROSS_COMPILE)gcc

hello: main.o libmessage.so
	$(CC) -o hello main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'
message.o: message.c message.h
	$(CC) -Wall -Wextra -fPIC -c message.c -o message.o
libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o
main.o: main.c message.h
	$(CC) -Wall -Wextra -c main.c -o main.o
clean:
	rm -f *.o *.so hello