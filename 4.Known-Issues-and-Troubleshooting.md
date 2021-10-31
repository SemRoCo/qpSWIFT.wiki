# Known Issues
 - Input Checking for C and C++ interfaces is not done. It is assumed that the inputs provided are in the correct format
 - qpSWIFT can run into trouble when the input data is extremely ill-conditioned. Please make sure that the matrices are well-conditioned
 - Currently, infeasibility detection is not performed in qpSWIFT. For infeasible problems, qpSWIFT gives an error of maximum iterations reached.

# Tips
 - To access the header files of the qpSWIFT library
```
get_target_property(qp_headers qpSWIFT::qpSWIFT-static INTERFACE_INCLUDE_DIRECTORIES)
get_target_property(qp_headers qpSWIFT::qpSWIFT-shared INTERFACE_INCLUDE_DIRECTORIES)
```
 - It may not always be necessary to use the maximum number of iterations while running the code. 40 iterations is usually sufficient for most problems
 - It is always recommended to compile the qpSWIFT library in "release" mode for maximum performance