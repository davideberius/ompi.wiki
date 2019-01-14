## What Are Software Performance Counters?
Software Performance Counters (SPCs) are modelled after [PAPI's](http://icl.utk.edu/papi/) hardware performance counters, but are designed to keep track of information that originates from software rather than hardware.  The basic idea is to add instrumentation to a software package to keep track of performance metrics of interest and expose them in a portable way.  Using SPCs within Open MPI can expose information about the internal operation of Open MPI that would otherwise not be available to users and tool developers.  These counters have been integrated with the MPI Tools Information interface (MPI_T) as performance variables, or pvars, to make this information more readily available to tool developers and users.  These counters can also be accessed through an mmap'd file at runtime.

## Building OMPI With SPC Support
By default, Open MPI does not build with SPCs enabled, so all of the instrumentation becomes no-ops.  Building Open MPI with SPCs is as simple as adding `--enable-spc` to your configure line.  Once SPCs have been built in, there are two MCA parameters that are used to manage SPCs at runtime.  The first is called `mpi_spc_attach` and is used to turn specific counters on.  If this MCA parameter is not set, all of the counters will be turned off by default.  To enable all of the counters, simply set this MCA parameter to 'all'.  To turn on only specific counters, simply set it to a comma separated list of counter names.  The other MCA parameter is called `mpi_spc_dump_enabled` and is used to turn on a feature that dumps all of the counter values for each process during MPI_Finalize.  This parameter is a boolean value that turns on the counter dumping feature when true and disables it when false.  This parameter is set to false by default.  Setting these MCA parameters can be done via the command line like so: `mpirun -np X --mca mpi_spc_attach OMPI_SPC_SEND,OMPI_SPC_RECV --mca mpi_spc_dump_enabled true ./your_app` or in an mca-params.conf file like so: 

`mpi_spc_attach = OMPI_SEND,OMPI_RECV`

`mpi_spc_dump_enabled = true`

## Using SPCs Through MPI_T
All of the SPC counters are registered with MPI_T as pvars, which means that they can be easily accessed by tools.  It is worth noting that if any of the SPCs fail to register with MPI_T, all counters are turned off with respect to MPI_T.  This is a design decision to create a fast translation between MPI_T indices and SPC indices.

The following is a simple example C program that will show how these counters could be used through MPI_T in practice.  Essentially, this example sends some number of messages of some size both specified by the user from process rank 0 to rank 1.  Rank 0 uses an MPI_T pvar to determine the number of times MPI_Send was called and rank 1 registers an MPI_T pvar to determine the number of times MPI_Recv was called.  This example can also be found in the examples directory of the Open MPI repository.

```c
/*                                                                                                                                                                                  
 * Copyright (c) 2018 The University of Tennessee and The University                                                                                                                
 *                    of Tennessee Research Foundation.  All rights                                                                                                                 
 *                    reserved.                                                                                                                                                     
 *                                                                                                                                                                                  
 * Simple example usage of SPCs through MPI_T.                                                                                                                                      
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include <mpi.h>

/* Sends 'num_messages' messages of 'message_size' bytes from rank 0 to rank 1.                                                                                                     
 * All messages are send synchronously and with the same tag in MPI_COMM_WORLD.                                                                                                     
 */
void message_exchange(int num_messages, int message_size)
{   
    int i, rank;
    /* Use calloc to initialize data to 0's */
    char *data = (char*)calloc(message_size, sizeof(char));
    MPI_Status status;

    MPI_Comm_rank(MPI_COMM_WORLD, &rank);

    if(rank == 0) {
        for(i = 0; i < num_messages; i++)
            MPI_Send(data, message_size, MPI_BYTE, 1, 123, MPI_COMM_WORLD);
    } else if(rank == 1) {
        for(i = 0; i < num_messages; i++)
            MPI_Recv(data, message_size, MPI_BYTE, 0, 123, MPI_COMM_WORLD, &status);
    }

    free(data);
}

int main(int argc, char **argv)
{   
    int num_messages, message_size;

    if(argc < 3) {
        printf("Usage: mpirun -np 2 --mca mpi_spc_attach all --mca mpi_spc_dump_enabled true \
./spc_example [num_messages] [message_size]\n");
        return -1;
    } else {
        num_messages = atoi(argv[1]);
        message_size = atoi(argv[2]);
    }

    int i, rank, size, provided, num, name_len, desc_len, verbosity, bind, var_class;
    int readonly, continuous, atomic, count, index;
    MPI_Datatype datatype;
    MPI_T_enum enumtype;
    MPI_Comm comm;
    char name[256], description[256];

    /* Counter names to be read by ranks 0 and 1 */
    char counter_names[2][40];
    sprintf(counter_names[0], "runtime_spc_OMPI_BYTES_SENT_USER");
    sprintf(counter_names[1], "runtime_spc_OMPI_BYTES_RECEIVED_USER");

    MPI_Init(NULL, NULL);
    MPI_T_init_thread(MPI_THREAD_SINGLE, &provided);

    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    if(size != 2) {
        fprintf(stderr, "ERROR: This test should be run with two MPI processes.\n");
        return -1;
    }

    /* Determine the MPI_T pvar indices for the OMPI_BYTES_SENT/RECIEVED_USER SPCs */
    index = -1;
    MPI_T_pvar_get_num(&num);
    for(i = 0; i < num; i++) {
        name_len = desc_len = 256;
        PMPI_T_pvar_get_info(i, name, &name_len, &verbosity,
                             &var_class, &datatype, &enumtype, description, &desc_len, &bind,
                             &readonly, &continuous, &atomic);
        if(strcmp(name, counter_names[rank]) == 0) {
            index = i;
            printf("[%d] %s -> %s\n", rank, name, description);
        }
    }

    /* Make sure we found the counters */
    if(index == -1) {
        fprintf(stderr, "ERROR: Couldn't find the appropriate SPC counter in the MPI_T pvars.\n");
        return -1;
    }

    int ret;
    long long value;

    MPI_T_pvar_session session;
    MPI_T_pvar_handle handle;
    /* Create the MPI_T sessions/handles for the counters and start the counters */
    ret = MPI_T_pvar_session_create(&session);
    ret = MPI_T_pvar_handle_alloc(session, index, NULL, &handle, &count);
    ret = MPI_T_pvar_start(session, handle);

    message_exchange(num_messages, message_size);

    ret = MPI_T_pvar_read(session, handle, &value);
    /* Print the counter values in order by rank */
    for(i = 0; i < 2; i++) {
        if(i == rank) {
            printf("[%d] Value Read: %lld\n", rank, value);
            fflush(stdout);
        }
        MPI_Barrier(MPI_COMM_WORLD);
    }
    /* Make sure we found the counters */
    if(index == -1) {
        fprintf(stderr, "ERROR: Couldn't find the appropriate SPC counter in the MPI_T pvars.\n");
        return -1;
    }

    int ret;
    long long value;

    MPI_T_pvar_session session;
    MPI_T_pvar_handle handle;
    /* Create the MPI_T sessions/handles for the counters and start the counters */
    ret = MPI_T_pvar_session_create(&session);
    ret = MPI_T_pvar_handle_alloc(session, index, NULL, &handle, &count);
    ret = MPI_T_pvar_start(session, handle);

    message_exchange(num_messages, message_size);

    ret = MPI_T_pvar_read(session, handle, &value);
    /* Print the counter values in order by rank */
    for(i = 0; i < 2; i++) {
        if(i == rank) {
            printf("[%d] Value Read: %lld\n", rank, value);
            fflush(stdout);
        }
        MPI_Barrier(MPI_COMM_WORLD);
    }
    /* Stop the MPI_T session, free the handle, and then free the session */
    ret = MPI_T_pvar_stop(session, handle);
    ret = MPI_T_pvar_handle_free(session, &handle);
    ret = MPI_T_pvar_session_free(&session);

    MPI_T_finalize();
    MPI_Finalize();

    return 0;
}
```

### List of Counters

|OMPI Stack Level|Name|Description|
| --- | --- | --- |
|MPI|OMPI_SEND|The number of times MPI_Send was called.|
|MPI|OMPI_RECV|The number of times MPI_Recv was called.|
|MPI|OMPI_ISEND|The number of times MPI_Isend was called.|
|MPI|OMPI_IRECV|The number of times MPI_Irecv was called.|
|MPI|OMPI_BCAST|The number of times MPI_Bcast was called.|
|MPI|OMPI_REDUCE|The number of times MPI_Reduce was called.|
|MPI|OMPI_ALLREDUCE|The number of times MPI_Allreduce was called.|
|MPI|OMPI_SCATTER|The number of times MPI_Scatter was called.|
|MPI|OMPI_GATHER|The number of times MPI_Gather was called.|
|MPI|OMPI_ALLTOALL|The number of times MPI_Alltoall was called.|
|MPI|OMPI_ALLGATHER|The number of times MPI_Allgather was called.|
|PML|OMPI_BYTES_RECEIVED_USER|The number of bytes received by the user through point-to-point communications. Note: Includes bytes transferred using internal RMA operations.|
|PML|OMPI_BYTES_RECEIVED_MPI|The number of bytes received by MPI through collective, control, or other internal communications.|
|PML|OMPI_BYTES_SENT_USER|The number of bytes sent by the user through point-to-point communications.  Note: Includes bytes transferred using internal RMA operations.|
|PML|OMPI_BYTES_SENT_MPI|The number of bytes sent by MPI through collective, control, or other internal communications.|
|PML|OMPI_BYTES_PUT|The number of bytes sent/received using RMA Put operations both through user-level Put functions and internal Put functions.|
|PML|OMPI_BYTES_GET|The number of bytes sent/received using RMA Get operations both through user-level Get functions and internal Get functions.|
|PML|OMPI_UNEXPECTED|The number of messages that arrived as unexpected messages.|
|PML|OMPI_OUT_OF_SEQUENCE|The number of messages that arrived out of the proper sequence.|
|PML|OMPI_MATCH_TIME|The number of microseconds spent matching unexpected messages.|
|PML|OMPI_OOS_MATCH_TIME|The number of microseconds spent matching out of sequence messages.|
|PML|OMPI_UNEXPECTED_IN_QUEUE|The number of messages that are currently in the unexpected message queue(s) of an MPI process.|
|PML|OMPI_OOS_IN_QUEUE|The number of messages that are currently in the out of sequence message queue(s) of an MPI process.|
|PML|OMPI_MAX_UNEXPECTED_IN_QUEUE|The maximum number of messages that the unexpected message queue(s) within an MPI process contained at once since the last reset of this counter.  Note: This counter is reset each time it is read.|
|PML|OMPI_MAX_OOS_IN_QUEUE|The maximum number of messages that the out of sequence message queue(s) within an MPI process contained at once since the last reset of this counter.  Note: This counter is reset each time it is read.|