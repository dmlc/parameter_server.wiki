# Codes 

## Folders
* system: system components
 * Customer: the base class of a shared object over network, such as parameters, or an application. It is identified by a string `name`.
 * Postoffice: maintains sending/receiving threads. A customer can send a message via `queue`
 * Van: a wrapper of zeromq socket
 * YellowPages: maintains information of nodes and customer information
 * RNode: a remote node. One can send tasks (out_task) or message to this node via `submit`, and wait they finished via `wait`. One can also receive tasks (in_task) or message from this remote node.
 * Executor: each customer is associated with an executor, which has an receiving/execution thread. The executor maintains all RNode (such as all server nodes) for this customer.
* proto: protobuf files
* parameter: shared paramaters, such as KVVector (sorted key-value vector), KVArray (unsorted key-value pairs)
* app: applications, such as risk minimization, LDA, deep neural networks 
* learner: optimization methods
* loss: loss function for risk minimization
* penalty: penalty function for riks minimization

## Conventions
* S*: C-pointer-like shared data structure, implemented by std::shared_ptr. Examples are SArray (shared array), SMatrix (shared matrix), SSparseMatrix (Shared sparse matrix)
* E*: eigen3 data structure, EArray, EMatrix, ...
