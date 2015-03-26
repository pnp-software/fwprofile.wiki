The project is migrated from [https://code.google.com/p/fwprofile/](https://code.google.com/p/fwprofile/).

## FW Profile - C1 Implementation
The Framework Profile (FW Profile) provides an unambiguous definition of State Machines, Procedures (Activity Diagrams) and RT Containers (encapsulation of threads). The C1 Implementation is a C-language implementation of these concepts. Its main features are:

* **Well-Defined Semantics**: clearly and unambiguously defined behaviour.
* **Minimal Memory Requirements**: core module footprint of a few kBytes.
* **Small CPU Demands**: one single level of indirection (due to actions and guards being implemented as function pointers).
* **Excellent Scalability**: memory footprint and CPU demands are independent of number and size of state machine and procedure instances.
* **High Reliability**: test suite with 100% code, branch, and condition coverage (excluding error branches for system calls).
* **Formal Specification**: user requirements formally specify the implementation.
* **Requirement Traceability**: all requirements are individually traced to their implementation and to verification evidence.
* **Documented Code**: doxygen documentation for all the source code.
* **Demo Application**: complete application demonstrating capabilities and mode of use.
* **Support for Extensibility**: an inheritance-like mechanism is provided through which a derived state machine or a derived procedure is created from a base state machine or base procedure by overriding some of its actions or guards.
* **Processor Architecture Independence**: independent of processor architecture, suitable for 8, 16, 32, 64-bit systems.
* **Simple programming interface**: allowing fast manual definition of state machines or activity diagrams directly at the C code level, or development of a code generator for a UML modeling tool.

These characteristics make the C1 Implementation especially well-suited for use in embedded and mission-critical applications.

## FW Profile
The State Machine and Procedure (Activity Diagram) concepts implemented by the C1 Implementation are defined by the FW Profile. The FW Profile is a specification-level modelling language defined as a restriction of UML. Its definition is publicly available under Downloads. Its main features are:

* Focus on the definition of behaviour independently of software-level design and implementation issues.
* Separate definition of functional and non-functional behaviour.
* Support for the definition of the behaviour of reusable software assets (Software Frameworks).
* Support for model checking with Spin

## Web-Based Modeling Tool and Code Generator
A web-based modeling tool is freely available to help design FW Profile state machines and procedures, and to automate the generation of the C-code which configures them. The tool can be accessed from [here](http://pnp-software.com/fwprofile/editor/), the most recent version is **3.0**.


