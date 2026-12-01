CXX = g++
CXXFLAGS = -O3 -std=c++17 -DOCL -I.

all: ocl-stream

ocl-stream: main.cpp OCLStream.cpp
	$(CXX) $(CXXFLAGS) main.cpp OCLStream.cpp -lOpenCL -o ocl-stream

windows:
	x86_64-w64-mingw32-g++ $(CXXFLAGS) -Iwindows-include main.cpp OCLStream.cpp /mnt/c/Windows/System32/OpenCL.dll -static -o ocl-stream.exe

clean:
	rm -f ocl-stream ocl-stream.exe

.PHONY: all windows clean
