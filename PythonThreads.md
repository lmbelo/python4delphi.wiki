# Running python code in Delphi threads

## Motivation

You may ask why should I want to run python code in Delphi threads.  The main reason is that you want to keep the main thread of your application running and serving the user, instead of blocking while waiting for python code to finish.  This is very important in GUI applications.

## Introduction

Up until Python 12, python has supported thread concurrency but not thread parallelism.   This means that you could not run two threads executing python code in parallel, even if your computer had multiple CPU cores. At any point in time only one thread could execute python code.  Python 12 introduces a way to run python threads in parallel.   This [P4D discussion](https://github.com/pyscripter/python4delphi/discussions/442) provides more details about this new feature of python 12, explains its limitations and shows how to use it with P4D.

The reason for the lack of parallelism is the infamous [Global Interpreter Lock](https://realpython.com/python-gil/) (aka GIL).  You need to get hold of the GIL to run python code or call any of the python API.  The P4D **TPythonThread** class encapsulates all the complexities related to the management of GIL.

## Preparation

When PythonEngine loads the python DLL, the main thread holds the GIL.  Before you can run python code in threads you must release the GIL.  TPythonThread has two class methods that allow you to release the GIL and then acquire back.

```pascal
    class procedure Py_Begin_Allow_Threads;
    class procedure Py_End_Allow_Threads;
```
*Py_Begin_Allow_Threads* saves the thread state and releases the GIL, whilst *Py_End_Allow_Threads* tries to get hold of GIL and restore the previous thread state.  You should only call *Py_Begin_Allow_Threads* if you alread hold the GIL.  Otherwise a deadlock will occur.

You should call *Py_Begin_Allow_Threads* in your main thread, after the python DLL was loaded, for example in your FormCreate event handler.  Also you can call *Py_End_Allow_Threads* when you are done executing python in threads.

## Running python code in Delphi threads (TPythonThread)

After releasing the GIL in the main thread, the steps required to run python code in threads (including the main thread) are:

1. Acquire the GIL
2. Run python code
3. Release the GIL

*TPythonThread*, a subclass of Delphi's *TThread*, encpsulates the complexity related to the above steps. You need to subclass *TPythonThread* and overwrite the abstract method *ExecuteWithPython*. Then you create and run instances of this subclass in the same way you run other Delphi threads.  Demo 33, provides an example of how use *TPythonThread*.

### TPythonThread properties

The main property you need to know about is *ThreadExecMode*.  It can take one of the following values (enumeration):

1. emNewState (default)
2. emNewInterpreter
3. emNewInterpreterOwnGIL (only available with Python 12)

In most cases what you want is the default value.  emNewInterpreter creates a so called subinterpreter, which is an isolated environnment for running python code.  Global variables and module imports from other threads are not available in the subinterpreter.  Finally, emNewInterpreterOwnGIL supports running python code in parallel, but it is only available in python 12 or later and has certain limitations discussed [here](https://github.com/pyscripter/python4delphi/discussions/442). 

## ThreadPythonExec

Instead of subclassing *TPythonThread* and overwriting its *ExecuteWithPython* method, you can use the newly introduced *ThreadPythonExec* function, which is a wrapper around *TPythonThread* that takes anonymous methods as arguments.  Its signature is:

```pascal
procedure ThreadPythonExec(ExecuteProc : TProc; TerminateProc : TProc = nil;
  WaitToFinish: Boolean = False; ThreadExecMode : TThreadExecMode = emNewState);
```
Here is an example of how to use it from your main thread:

```pascal
ThreadPythonExec(
procedure
begin
  GetPythonEngine.ExecString(SomePythonScript);
end);
```
The optional *TerminateProc*, if provided it is executed in the main thread when the thread finishes using *TThread.Queue*.  This is useful, if say you want to update your GUI when the thread exits.  The *ThreadExecMode* parameter has been explained above.  If *WaitToFinish* is True, blocks the main thread until the python thread finishes.  This beats the objective of running python code in threads though.

##  Running python code in Tasks or other threads including the main thread

If you are using the System.Threading module you may want to run python code inside a task.  Also you may want to run python code in threads other than those descending from *TPythonThread*.  You still have to go through the steps mentioned above:

1. Acquire the GIL
2. Run python code
3. Release the GIL

The newly introduced function *SafePyEngine* simplifies the above steps.  This is an example of how to run python code inside a threading Task.

```pascal
Task := TTask.Create(
procedure
var
  Py: IPyEngineAndGIL;  
begin
  Py := SafePyEngine;
  Py.Engine.ExecString(SomePythonScript);
end);
Task.Start;
```
SafePyEngine acquires the GIL and returns an Interface.  Upon destruction, the Interface releases the GIL.

## Avoiding deadlocks

Python threads created using python's threading module are managed by python.  Python switches execution between them at regular time intervals.  This is not the case for Delphi threads running python code.   Acquiring the GIL is a blocking operation.  It blocks until the GIL becomes available.  So, it is important that you release the GIL ASAP giving the opportunity to other threads to run python code.  Here is an example of how to do that.

```pascal
var Thread := TThread.CreateAnonymousThread(
procedure
var
  Py: IPyEngineAndGIL;
begin
  Py := SafePyEngine; // Gets the GIL which is automatically released at the end of the procedure.
  while not TThread.Current.Terminated do
  begin
    // Run some python code 
    TPythonThread.Py_Begin_Allow_Threads; // Release the GIL
    // Issue an HTTP Request and wait for the response
    // Other threads can run python code
    TPythonThread.Py_End_Allow_Threads; // Acquire the GIL
    // Run some more python code
    TPythonThread.Py_Begin_Allow_Threads; // Release the GIL
    // Call TThread.Synchronize to update the GUI
    // Other threads can run python code
    TPythonThread.Py_End_Allow_Threads; // Acquire the GIL
  end;
end);
Thread.Start;
```