TARGET = final_app
OBJS = main.o src1.o src2.o src3.o

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJS)
	gcc $(OBJS) -o $(TARGET)

main.o: main.c src.h
	gcc -c main.c -o main.o

ifeq ($(BUILD_METHOD), include)
    include make1.mk
    include make2.mk
    include make3.mk
else

src1.o:
	$(MAKE) -f make1.mk src1.o

src2.o:
	$(MAKE) -f make2.mk src2.o

src3.o:
	$(MAKE) -f make3.mk src3.o
endif

clean:
	rm -f $(TARGET) *.o