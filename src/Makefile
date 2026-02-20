# defaults for Linux

TARGET = linux
CC = gcc
LIB = -lm -lasound -pthread -lpthread -lrt
COPTS = -D_GNU_SOURCE -Wall -march=native -O3
# COPTS = -D_GNU_SOURCE -Wall -march=native -g # -O3

UNAME_S = $(shell uname -s)

ifeq ($(UNAME_S), Darwin)
	CC = clang
	LIB = -lm -pthread -lpthread -framework CoreAudio -framework CoreFoundation 
	TARGET = darwin
	COPTS = -g -D_GNU_SOURCE -D_IS_OSX_ -Wall -arch arm64  -arch x86_64
	# COPTS = -D_GNU_SOURCE -D_IS_OSX_ -Wall -arch arm64 
	# DOPTS = -Wl,-stack_size,0x800000
endif

OUT = build/$(TARGET)
WINOUT = build/win

SKRED = $(OUT)/skred

SKOPE = $(OUT)/skope

all : $(SKOPE)

$(OUT)/util.o : util.c
	$(CC) $(COPTS) -c $< -o $@

$(OUT)/skred-mem.o : skred-mem.c
	mkdir -p $(OUT)
	$(CC) $(COPTS) -c $< -o $@

$(SKOPE) :
	mkdir -p $(OUT)
	$(MAKE) -f Makefile.$(TARGET).skope

clean :
	rm -rf build
	cd raylib/src && make clean
