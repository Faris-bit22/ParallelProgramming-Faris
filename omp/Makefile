CXX = g++
CXXFLAGS = -O3 -std=c++17 -fopenmp -DOMP

all: omp-stream

omp-stream: main.cpp OMPStream.cpp
	$(CXX) $(CXXFLAGS) main.cpp OMPStream.cpp -o omp-stream

clean:
	rm -f omp-stream

.PHONY: all clean
