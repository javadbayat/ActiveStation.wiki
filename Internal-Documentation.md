This document provides an insight into the internal implementation of **the Active Station technology**. It is assumed that the reader is familiar with the basic usage of Active Station, as discussed in [the main documentation](https://github.com/javadbayat/ActiveStation/blob/main/docs/writing-project.md).

# Terminology
Throughout this document, **the Active Station static library**, which must be linked with every server DLL, is referred to as *the kernel*.

The two functions `LoadStation` and `StationGetObject` - which the user references directly in the code of the client script and the server DLL - are called *terminal functions*.

# Instantiation Mechanism
Consider the client script calls the terminal function `LoadStation`, as follows, to instantiate the Station object provided by the module `Sample.dll`:

```js
var station = LoadStation("Sample.dll");
```

Now let's look into how the `LoadStation` function internally loads the specified module and does the instantiation.

First, `LoadStation` starts the `rundll32.exe` program by running the following command line, which includes the module name passed in (`Sample.dll`). It then waits for the `rundll32` process to terminate.

```
rundll32 Sample.dll,StationInject
```

The following steps are taken during the execution of the `rundll32` process:

1. First, `rundll32` loads the DLL file `Sample.dll` and calls the entry-point function `StationInject`, which is defined in *the kernel* and exported by the DLL.
2. `StationInject` enables the [`SeDebugPrivilege` privilege](https://learn.microsoft.com/en-us/windows/win32/secauthz/privilege-constants), which is required for [DLL injection](https://en.wikipedia.org/wiki/DLL_injection).
3. `StationInject` uses the [Tool Help 32 APIs](https://learn.microsoft.com/en-us/windows/win32/api/_toolhelp/) to search for its parent process which is supposed to be the host process of the client script (e.g. the `wscript.exe` or `mshta.exe` process). As a result, `StationInject` gets the process identifier of the client script, and then uses it to open a handle to that process.
4. `StationInject` then injects the DLL into the client script process.
5. After the server DLL is injected, `StationInject` creates a remote thread in the context of the client script process; the starting address for this new thread is set to the kernel-defined function `StationEstablish` residing in the injected DLL.
6. When the `StationEstablish` function begins executing in the context of the client script process, it first initializes COM with the multithreaded concurrency model.
7. `StationEstablish` calls the terminal function `StationGetObject`, which actually instantiates the Station object and returns a pointer to the base `IUnknown` interface on the Station object.
8. `StationEstablish` creates an OBJREF moniker for the Station object that it has just obtained (see [`CreateObjrefMoniker`](https://learn.microsoft.com/en-us/windows/win32/api/objbase/nf-objbase-createobjrefmoniker)).
9. `StationEstablish` assigns the OBJREF moniker string to an [environment variable](https://learn.microsoft.com/en-us/windows/win32/procthread/environment-variables) named `ActiveStation`.
10. `StationEstablish` signals to the `StationInject` function that it has finished its work. Then `StationEstablish` goes to permanent sleep (i.e `Sleep(INFINITE);`).
11. `StationInject` receives the signal and returns, so the `rundll32` process finally exits.

After the `rundll32` process terminates, the `LoadStation` function retrieves the OBJREF moniker from the `ActiveStation` environment variable. Next, it uses the [`GetObject`](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/scripting-articles/7tf9xwsc(v=vs.84)) function to get the Station object represented by the OBJREF moniker. Then it destroys that environment variable as a clean-up operation, and eventually returns the Station object.
