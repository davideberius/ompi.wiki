## What Are Software Performance Counters?
Software Performance Counters (SPCs) are modelled after [PAPI's](http://icl.utk.edu/papi/) hardware performance counters, but are designed to keep track of information that originates from software rather than hardware.  The basic idea is to add instrumentation to a software package to keep track of performance metrics of interest and expose them in a portable way.  Using SPCs within Open MPI can expose information about the internal operation of Open MPI that would otherwise not be available to users and tool developers.  These counters have been integrated with the MPI Tools Information interface (MPI_T) as performance variables, or pvars, to make this information more readily available to tool developers and users.  These counters can also be accessed through an mmap'd file at runtime.

## Building OMPI With SPC Support
By default, Open MPI does not build with SPCs enabled, so all of the instrumentation becomes no-ops.  Building Open MPI with SPCs is as simple as adding `--enable-spc` to your configure line.  Once SPCs have been built in, there are two MCA parameters that are used to manage SPCs at runtime.  The first is called `mpi_spc_attach` and is used to turn specific counters on.  If this MCA parameter is not set, all of the counters will be turned off by default.  To enable all of the counters, simply set this MCA parameter to 'all'.  To turn on only specific counters, simply set it to a comma separated list of counter names.  The other MCA parameter is called `mpi_spc_dump_enabled` and is used to turn on a feature that dumps all of the counter values for each process during MPI_Finalize.  This parameter is a boolean value that turns on the counter dumping feature when true and disables it when false.  This parameter is set to false by default.  Setting these MCA parameters can be done via the command line like so: `mpirun -np X --mca mpi_spc_attach OMPI_SPC_SEND,OMPI_SPC_RECV --mca mpi_spc_dump_enabled true ./your_app` or in an mca-params.conf file like so: 

`mpi_spc_attach = OMPI_SPC_SEND,OMPI_SPC_RECV`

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
||OMPI_SPC_SEND|The number of times MPI_Send was called.|
||OMPI_SPC_BSEND|The number of times MPI_Bsend was called.|
||OMPI_SPC_RSEND|The number of times MPI_Rsend was called.|
||OMPI_SPC_SSEND|The number of times MPI_Ssend was called.|
||OMPI_SPC_RECV|The number of times MPI_Recv was called.|
||OMPI_SPC_MRECV|The number of times MPI_Mrecv was called.|
||OMPI_SPC_ISEND|The number of times MPI_Isend was called.|
||OMPI_SPC_IBSEND|The number of times MPI_Ibsend was called.|
||OMPI_SPC_IRSEND|The number of times MPI_Irsend was called.|
||OMPI_SPC_ISSEND|The number of times MPI_Issend was called.|
||OMPI_SPC_IRECV|The number of times MPI_Irecv was called.|
||OMPI_SPC_SENDRECV|The number of times MPI_Sendrecv was called.|
||OMPI_SPC_SENDRECV_REPLACE|The number of times MPI_Sendrecv_replace was called.|
||OMPI_SPC_PUT|The number of times MPI_Put was called.|
||OMPI_SPC_RPUT|The number of times MPI_Rput was called.|
||OMPI_SPC_GET|The number of times MPI_Get was called.|
||OMPI_SPC_RGET|The number of times MPI_Rget was called.|
||OMPI_SPC_PROBE|The number of times MPI_Probe was called.|
||OMPI_SPC_IPROBE|The number of times MPI_Iprobe was called.|
||OMPI_SPC_BCAST|The number of times MPI_Bcast was called.|
||OMPI_SPC_IBCAST|The number of times MPI_Ibcast was called.|
||OMPI_SPC_BCAST_INIT|The number of times MPIX_Bcast_init was called.|
||OMPI_SPC_REDUCE|The number of times MPI_Reduce was called.|
||OMPI_SPC_REDUCE_SCATTER|The number of times MPI_Reduce_scatter was called.|
||OMPI_SPC_REDUCE_SCATTER_BLOCK|The number of times MPI_Reduce_scatter_block was called.|
||OMPI_SPC_IREDUCE|The number of times MPI_Ireduce was called.|
||OMPI_SPC_IREDUCE_SCATTER|The number of times MPI_Ireduce_scatter was called.|
||OMPI_SPC_IREDUCE_SCATTER_BLOCK|The number of times MPI_Ireduce_scatter_block was called.|
||OMPI_SPC_REDUCE_INIT|The number of times MPIX_Reduce_init was called.|
||OMPI_SPC_REDUCE_SCATTER_INIT|The number of times MPIX_Reduce_scatter_init was called.|
||OMPI_SPC_REDUCE_SCATTER_BLOCK_INIT|The number of times MPIX_Reduce_scatter_block_init was called.|
||OMPI_SPC_ALLREDUCE|The number of times MPI_Allreduce was called.|
||OMPI_SPC_IALLREDUCE|The number of times MPI_Iallreduce was called.|
||OMPI_SPC_ALLREDUCE_INIT|The number of times MPIX_Allreduce_init was called.|
||OMPI_SPC_SCAN|The number of times MPI_Scan was called.|
||OMPI_SPC_EXSCAN|The number of times MPI_Exscan was called.|
||OMPI_SPC_ISCAN|The number of times MPI_Iscan was called.|
||OMPI_SPC_IEXSCAN|The number of times MPI_Iexscan was called.|
||OMPI_SPC_SCAN_INIT|The number of times MPIX_Scan_init was called.|
||OMPI_SPC_EXSCAN_INIT|The number of times MPIX_Exscan_init was called.|
||OMPI_SPC_SCATTER|The number of times MPI_Scatter was called.|
||OMPI_SPC_SCATTERV|The number of times MPI_Scatterv was called.|
||OMPI_SPC_ISCATTER|The number of times MPI_Iscatter was called.|
||OMPI_SPC_ISCATTERV|The number of times MPI_Iscatterv was called.|
||OMPI_SPC_SCATTER_INIT|The number of times MPIX_Scatter_init was called.|
||OMPI_SPC_SCATTERV_INIT|The number of times MPIX_Scatterv_init was called.|
||OMPI_SPC_GATHER|The number of times MPI_Gather was called.|
||OMPI_SPC_GATHERV|The number of times MPI_Gatherv was called.|
||OMPI_SPC_IGATHER|The number of times MPI_Igather was called.|
||OMPI_SPC_IGATHERV|The number of times MPI_Igatherv was called.|
||OMPI_SPC_GATHER_INIT|The number of times MPIX_Gather_init was called.|
||OMPI_SPC_GATHERV_INIT|The number of times MPIX_Gatherv_init was called.|
||OMPI_SPC_ALLTOALL|The number of times MPI_Alltoall was called.|
||OMPI_SPC_ALLTOALLV|The number of times MPI_Alltoallv was called.|
||OMPI_SPC_ALLTOALLW|The number of times MPI_Alltoallw was called.|
||OMPI_SPC_IALLTOALL|The number of times MPI_Ialltoall was called.|
||OMPI_SPC_IALLTOALLV|The number of times MPI_Ialltoallv was called.|
||OMPI_SPC_IALLTOALLW|The number of times MPI_Ialltoallw was called.|
||OMPI_SPC_ALLTOALL_INIT|The number of times MPIX_Alltoall_init was called.|
||OMPI_SPC_ALLTOALLV_INIT|The number of times MPIX_Alltoallv_init was called.|
||OMPI_SPC_ALLTOALLW_INIT|The number of times MPIX_Alltoallw_init was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALL|The number of times MPI_Neighbor_alltoall was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLV|The number of times MPI_Neighbor_alltoallv was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLW|The number of times MPI_Neighbor_alltoallw was called.|
||OMPI_SPC_INEIGHBOR_ALLTOALL|The number of times MPI_Ineighbor_alltoall was called.|
||OMPI_SPC_INEIGHBOR_ALLTOALLV|The number of times MPI_Ineighbor_alltoallv was called.|
||OMPI_SPC_INEIGHBOR_ALLTOALLW|The number of times MPI_Ineighbor_alltoallw was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALL_INIT|The number of times MPIX_Neighbor_alltoall_init was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLV_INIT|The number of times MPIX_Neighbor_alltoallv_init was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLW_INIT|The number of times MPIX_Neighbor_alltoallw_init was called.|
||OMPI_SPC_ALLGATHER|The number of times MPI_Allgather was called.|
||OMPI_SPC_ALLGATHERV|The number of times MPI_Allgatherv was called.|
||OMPI_SPC_IALLGATHER|The number of times MPI_Iallgather was called.|
||OMPI_SPC_IALLGATHERV|The number of times MPI_Iallgatherv was called.|
||OMPI_SPC_ALLGATHER_INIT|The number of times MPIX_Allgather_init was called.|
||OMPI_SPC_ALLGATHERV_INIT|The number of times MPIX_Allgatherv_init was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHER|The number of times MPI_Neighbor_allgather was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHERV|The number of times MPI_Neighbor_allgatherv was called.|
||OMPI_SPC_INEIGHBOR_ALLGATHER|The number of times MPI_Ineighbor_allgather was called.|
||OMPI_SPC_INEIGHBOR_ALLGATHERV|The number of times MPI_Ineighbor_allgatherv was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHER_INIT|The number of times MPIX_Neighbor_allgather_init was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHERV_INIT|The number of times MPIX_Neighbor_allgatherv_init was called.|
||OMPI_SPC_TEST|The number of times MPI_Test was called.|
||OMPI_SPC_TESTALL|The number of times MPI_Testall was called.|
||OMPI_SPC_TESTANY|The number of times MPI_Testany was called.|
||OMPI_SPC_TESTSOME|The number of times MPI_Testsome was called.|
||OMPI_SPC_WAIT|The number of times MPI_Wait was called.|
||OMPI_SPC_WAITALL|The number of times MPI_Waitall was called.|
||OMPI_SPC_WAITANY|The number of times MPI_Waitany was called.|
||OMPI_SPC_WAITSOME|The number of times MPI_Waitsome was called.|
||OMPI_SPC_BARRIER|The number of times MPI_Barrier was called.|
||OMPI_SPC_IBARRIER|The number of times MPI_Ibarrier was called.|
||OMPI_SPC_BARRIER_INIT|The number of times MPIX_Barrier_init was called.|
||OMPI_SPC_WTIME|The number of times MPI_Wtime was called.|
||OMPI_SPC_CANCEL|The number of times MPI_Cancel was called.|
||OMPI_SPC_BYTES_RECEIVED_USER|The number of bytes received by the user through point-to-point communications. Note: Includes bytes transferred using internal RMA operations.|
||OMPI_SPC_BYTES_RECEIVED_MPI|The number of bytes received by MPI through collective, control, or other internal communications.|
||OMPI_SPC_BYTES_SENT_USER|The number of bytes sent by the user through point-to-point communications.  Note: Includes bytes transferred using internal RMA operations.|
||OMPI_SPC_BYTES_SENT_MPI|The number of bytes sent by MPI through collective, control, or other internal communications.|
||OMPI_SPC_BYTES_PUT|The number of bytes sent/received using RMA Put operations both through user-level Put functions and internal Put functions.|
||OMPI_SPC_BYTES_GET|The number of bytes sent/received using RMA Get operations both through user-level Get functions and internal Get functions.|
||OMPI_SPC_UNEXPECTED|The number of messages that arrived as unexpected messages.|
||OMPI_SPC_OUT_OF_SEQUENCE|The number of messages that arrived out of the proper sequence.|
||OMPI_SPC_OOS_QUEUE_HOPS|The number of times we jumped to the next element in the out of sequence message queue's ordered list.|
||OMPI_SPC_MATCH_TIME|The number of microseconds spent matching unexpected messages.  Note: The timer used on the back end is in cycles, which could potentially be problematic on a system where the clock frequency can change.  On such a system, this counter could be inaccurate since we assume a fixed clock rate.|
||OMPI_SPC_MATCH_QUEUE_TIME|The number of microseconds spent inserting unexpected messages into the unexpected message queue.  Note: The timer used on the back end is in cycles, which could potentially be problematic on a system where the clock frequency can change.  On such a system, this counter could be inaccurate since we assume a fixed clock rate.|
||OMPI_SPC_UNEXPECTED_IN_QUEUE|The number of messages that are currently in the unexpected message queue(s) of an MPI process.|
||OMPI_SPC_OOS_IN_QUEUE|The number of messages that are currently in the out of sequence message queue(s) of an MPI process.|
||OMPI_SPC_MAX_UNEXPECTED_IN_QUEUE|The maximum number of messages that the unexpected message queue(s) within an MPI process contained at once since the last reset of this counter. Note: This counter is reset each time it is read.|
||OMPI_SPC_MAX_OOS_IN_QUEUE|The maximum number of messages that the out of sequence message queue(s) within an MPI process contained at once since the last reset of this counter. Note: This counter is reset each time it is read.|
||OMPI_SPC_BASE_BCAST_LINEAR|The number of times the base broadcast used the linear algorithm.|
||OMPI_SPC_BASE_BCAST_CHAIN|The number of times the base broadcast used the chain algorithm.|
||OMPI_SPC_BASE_BCAST_PIPELINE|The number of times the base broadcast used the pipeline algorithm.|
||OMPI_SPC_BASE_BCAST_SPLIT_BINTREE|The number of times the base broadcast used the split binary tree algorithm.|
||OMPI_SPC_BASE_BCAST_BINTREE|The number of times the base broadcast used the binary tree algorithm.|
||OMPI_SPC_BASE_BCAST_BINOMIAL|The number of times the base broadcast used the binomial algorithm.|
||OMPI_SPC_BASE_REDUCE_CHAIN|The number of times the base reduce used the chain algorithm.|
||OMPI_SPC_BASE_REDUCE_PIPELINE|The number of times the base reduce used the pipeline algorithm.|
||OMPI_SPC_BASE_REDUCE_BINARY|The number of times the base reduce used the binary tree algorithm.|
||OMPI_SPC_BASE_REDUCE_BINOMIAL|The number of times the base reduce used the binomial tree algorithm.|
||OMPI_SPC_BASE_REDUCE_IN_ORDER_BINTREE|The number of times the base reduce used the in order binary tree algorithm.|
||OMPI_SPC_BASE_REDUCE_LINEAR|The number of times the base reduce used the basic linear algorithm.|
||OMPI_SPC_BASE_REDUCE_SCATTER_NONOVERLAPPING|The number of times the base reduce scatter used the nonoverlapping algorithm.|
||OMPI_SPC_BASE_REDUCE_SCATTER_RECURSIVE_HALVING|The number of times the base reduce scatter used the recursive halving algorithm.|
||OMPI_SPC_BASE_REDUCE_SCATTER_RING|The number of times the base reduce scatter used the ring algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_NONOVERLAPPING|The number of times the base allreduce used the nonoverlapping algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_RECURSIVE_DOUBLING|The number of times the base allreduce used the recursive doubling algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_RING|The number of times the base allreduce used the ring algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_RING_SEGMENTED|The number of times the base allreduce used the segmented ring algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_LINEAR|The number of times the base allreduce used the linear algorithm.|
||OMPI_SPC_BASE_SCATTER_BINOMIAL|The number of times the base scatter used the binomial tree algorithm.|
||OMPI_SPC_BASE_SCATTER_LINEAR|The number of times the base scatter used the linear algorithm.|
||OMPI_SPC_BASE_GATHER_BINOMIAL|The number of times the base gather used the binomial tree algorithm.|
||OMPI_SPC_BASE_GATHER_LINEAR_SYNC|The number of times the base gather used the synchronous linear algorithm.|
||OMPI_SPC_BASE_GATHER_LINEAR|The number of times the base gather used the linear algorithm.|
||OMPI_SPC_BASE_ALLTOALL_INPLACE|The number of times the base alltoall used the in-place algorithm.|
||OMPI_SPC_BASE_ALLTOALL_PAIRWISE|The number of times the base alltoall used the pairwise algorithm.|
||OMPI_SPC_BASE_ALLTOALL_BRUCK|The number of times the base alltoall used the bruc||OMPI_SPC_SEND|The number of times MPI_Send was called.|
||OMPI_SPC_BSEND|The number of times MPI_Bsend was called.|
||OMPI_SPC_RSEND|The number of times MPI_Rsend was called.|
||OMPI_SPC_SSEND|The number of times MPI_Ssend was called.|
||OMPI_SPC_RECV|The number of times MPI_Recv was called.|
||OMPI_SPC_MRECV|The number of times MPI_Mrecv was called.|
||OMPI_SPC_ISEND|The number of times MPI_Isend was called.|
||OMPI_SPC_IBSEND|The number of times MPI_Ibsend was called.|
||OMPI_SPC_IRSEND|The number of times MPI_Irsend was called.|
||OMPI_SPC_ISSEND|The number of times MPI_Issend was called.|
||OMPI_SPC_IRECV|The number of times MPI_Irecv was called.|
||OMPI_SPC_SENDRECV|The number of times MPI_Sendrecv was called.|
||OMPI_SPC_SENDRECV_REPLACE|The number of times MPI_Sendrecv_replace was called.|
||OMPI_SPC_PUT|The number of times MPI_Put was called.|
||OMPI_SPC_RPUT|The number of times MPI_Rput was called.|
||OMPI_SPC_GET|The number of times MPI_Get was called.|
||OMPI_SPC_RGET|The number of times MPI_Rget was called.|
||OMPI_SPC_PROBE|The number of times MPI_Probe was called.|
||OMPI_SPC_IPROBE|The number of times MPI_Iprobe was called.|
||OMPI_SPC_BCAST|The number of times MPI_Bcast was called.|
||OMPI_SPC_IBCAST|The number of times MPI_Ibcast was called.|
||OMPI_SPC_BCAST_INIT|The number of times MPIX_Bcast_init was called.|
||OMPI_SPC_REDUCE|The number of times MPI_Reduce was called.|
||OMPI_SPC_REDUCE_SCATTER|The number of times MPI_Reduce_scatter was called.|
||OMPI_SPC_REDUCE_SCATTER_BLOCK|The number of times MPI_Reduce_scatter_block was called.|
||OMPI_SPC_IREDUCE|The number of times MPI_Ireduce was called.|
||OMPI_SPC_IREDUCE_SCATTER|The number of times MPI_Ireduce_scatter was called.|
||OMPI_SPC_IREDUCE_SCATTER_BLOCK|The number of times MPI_Ireduce_scatter_block was called.|
||OMPI_SPC_REDUCE_INIT|The number of times MPIX_Reduce_init was called.|
||OMPI_SPC_REDUCE_SCATTER_INIT|The number of times MPIX_Reduce_scatter_init was called.|
||OMPI_SPC_REDUCE_SCATTER_BLOCK_INIT|The number of times MPIX_Reduce_scatter_block_init was called.|
||OMPI_SPC_ALLREDUCE|The number of times MPI_Allreduce was called.|
||OMPI_SPC_IALLREDUCE|The number of times MPI_Iallreduce was called.|
||OMPI_SPC_ALLREDUCE_INIT|The number of times MPIX_Allreduce_init was called.|
||OMPI_SPC_SCAN|The number of times MPI_Scan was called.|
||OMPI_SPC_EXSCAN|The number of times MPI_Exscan was called.|
||OMPI_SPC_ISCAN|The number of times MPI_Iscan was called.|
||OMPI_SPC_IEXSCAN|The number of times MPI_Iexscan was called.|
||OMPI_SPC_SCAN_INIT|The number of times MPIX_Scan_init was called.|
||OMPI_SPC_EXSCAN_INIT|The number of times MPIX_Exscan_init was called.|
||OMPI_SPC_SCATTER|The number of times MPI_Scatter was called.|
||OMPI_SPC_SCATTERV|The number of times MPI_Scatterv was called.|
||OMPI_SPC_ISCATTER|The number of times MPI_Iscatter was called.|
||OMPI_SPC_ISCATTERV|The number of times MPI_Iscatterv was called.|
||OMPI_SPC_SCATTER_INIT|The number of times MPIX_Scatter_init was called.|
||OMPI_SPC_SCATTERV_INIT|The number of times MPIX_Scatterv_init was called.|
||OMPI_SPC_GATHER|The number of times MPI_Gather was called.|
||OMPI_SPC_GATHERV|The number of times MPI_Gatherv was called.|
||OMPI_SPC_IGATHER|The number of times MPI_Igather was called.|
||OMPI_SPC_IGATHERV|The number of times MPI_Igatherv was called.|
||OMPI_SPC_GATHER_INIT|The number of times MPIX_Gather_init was called.|
||OMPI_SPC_GATHERV_INIT|The number of times MPIX_Gatherv_init was called.|
||OMPI_SPC_ALLTOALL|The number of times MPI_Alltoall was called.|
||OMPI_SPC_ALLTOALLV|The number of times MPI_Alltoallv was called.|
||OMPI_SPC_ALLTOALLW|The number of times MPI_Alltoallw was called.|
||OMPI_SPC_IALLTOALL|The number of times MPI_Ialltoall was called.|
||OMPI_SPC_IALLTOALLV|The number of times MPI_Ialltoallv was called.|
||OMPI_SPC_IALLTOALLW|The number of times MPI_Ialltoallw was called.|
||OMPI_SPC_ALLTOALL_INIT|The number of times MPIX_Alltoall_init was called.|
||OMPI_SPC_ALLTOALLV_INIT|The number of times MPIX_Alltoallv_init was called.|
||OMPI_SPC_ALLTOALLW_INIT|The number of times MPIX_Alltoallw_init was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALL|The number of times MPI_Neighbor_alltoall was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLV|The number of times MPI_Neighbor_alltoallv was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLW|The number of times MPI_Neighbor_alltoallw was called.|
||OMPI_SPC_INEIGHBOR_ALLTOALL|The number of times MPI_Ineighbor_alltoall was called.|
||OMPI_SPC_INEIGHBOR_ALLTOALLV|The number of times MPI_Ineighbor_alltoallv was called.|
||OMPI_SPC_INEIGHBOR_ALLTOALLW|The number of times MPI_Ineighbor_alltoallw was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALL_INIT|The number of times MPIX_Neighbor_alltoall_init was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLV_INIT|The number of times MPIX_Neighbor_alltoallv_init was called.|
||OMPI_SPC_NEIGHBOR_ALLTOALLW_INIT|The number of times MPIX_Neighbor_alltoallw_init was called.|
||OMPI_SPC_ALLGATHER|The number of times MPI_Allgather was called.|
||OMPI_SPC_ALLGATHERV|The number of times MPI_Allgatherv was called.|
||OMPI_SPC_IALLGATHER|The number of times MPI_Iallgather was called.|
||OMPI_SPC_IALLGATHERV|The number of times MPI_Iallgatherv was called.|
||OMPI_SPC_ALLGATHER_INIT|The number of times MPIX_Allgather_init was called.|
||OMPI_SPC_ALLGATHERV_INIT|The number of times MPIX_Allgatherv_init was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHER|The number of times MPI_Neighbor_allgather was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHERV|The number of times MPI_Neighbor_allgatherv was called.|
||OMPI_SPC_INEIGHBOR_ALLGATHER|The number of times MPI_Ineighbor_allgather was called.|
||OMPI_SPC_INEIGHBOR_ALLGATHERV|The number of times MPI_Ineighbor_allgatherv was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHER_INIT|The number of times MPIX_Neighbor_allgather_init was called.|
||OMPI_SPC_NEIGHBOR_ALLGATHERV_INIT|The number of times MPIX_Neighbor_allgatherv_init was called.|
||OMPI_SPC_TEST|The number of times MPI_Test was called.|
||OMPI_SPC_TESTALL|The number of times MPI_Testall was called.|
||OMPI_SPC_TESTANY|The number of times MPI_Testany was called.|
||OMPI_SPC_TESTSOME|The number of times MPI_Testsome was called.|
||OMPI_SPC_WAIT|The number of times MPI_Wait was called.|
||OMPI_SPC_WAITALL|The number of times MPI_Waitall was called.|
||OMPI_SPC_WAITANY|The number of times MPI_Waitany was called.|
||OMPI_SPC_WAITSOME|The number of times MPI_Waitsome was called.|
||OMPI_SPC_BARRIER|The number of times MPI_Barrier was called.|
||OMPI_SPC_IBARRIER|The number of times MPI_Ibarrier was called.|
||OMPI_SPC_BARRIER_INIT|The number of times MPIX_Barrier_init was called.|
||OMPI_SPC_WTIME|The number of times MPI_Wtime was called.|
||OMPI_SPC_CANCEL|The number of times MPI_Cancel was called.|
||OMPI_SPC_BYTES_RECEIVED_USER|The number of bytes received by the user through point-to-point communications. Note: Includes bytes transferred using internal RMA operations.|
||OMPI_SPC_BYTES_RECEIVED_MPI|The number of bytes received by MPI through collective, control, or other internal communications.|
||OMPI_SPC_BYTES_SENT_USER|The number of bytes sent by the user through point-to-point communications.  Note: Includes bytes transferred using internal RMA operations.|
||OMPI_SPC_BYTES_SENT_MPI|The number of bytes sent by MPI through collective, control, or other internal communications.|
||OMPI_SPC_BYTES_PUT|The number of bytes sent/received using RMA Put operations both through user-level Put functions and internal Put functions.|
||OMPI_SPC_BYTES_GET|The number of bytes sent/received using RMA Get operations both through user-level Get functions and internal Get functions.|
||OMPI_SPC_UNEXPECTED|The number of messages that arrived as unexpected messages.|
||OMPI_SPC_OUT_OF_SEQUENCE|The number of messages that arrived out of the proper sequence.|
||OMPI_SPC_OOS_QUEUE_HOPS|The number of times we jumped to the next element in the out of sequence message queue's ordered list.|
||OMPI_SPC_MATCH_TIME|The number of microseconds spent matching unexpected messages.  Note: The timer used on the back end is in cycles, which could potentially be problematic on a system where the clock frequency can k algorithm.|
||OMPI_SPC_BASE_ALLTOALL_LINEAR_SYNC|The number of times the base alltoall used the synchronous linear algorithm.|
||OMPI_SPC_BASE_ALLTOALL_TWO_PROCS|The number of times the base alltoall used the two process algorithm.|
||OMPI_SPC_BASE_ALLTOALL_LINEAR|The number of times the base alltoall used the linear algorithm.|
||OMPI_SPC_BASE_ALLGATHER_BRUCK|The number of times the base allgather used the bruck algorithm.|
||OMPI_SPC_BASE_ALLGATHER_RECURSIVE_DOUBLING|The number of times the base allgather used the recursive doubling algorithm.|
||OMPI_SPC_BASE_ALLGATHER_RING|The number of times the base allgather used the ring algorithm.|
||OMPI_SPC_BASE_ALLGATHER_NEIGHBOR_EXCHANGE|The number of times the base allgather used the neighbor exchange algorithm.|
||OMPI_SPC_BASE_ALLGATHER_TWO_PROCS|The number of times the base allgather used the two process algorithm.|
||OMPI_SPC_BASE_ALLGATHER_LINEAR|The number of times the base allgather used the linear algorithm.|
||OMPI_SPC_BASE_BARRIER_DOUBLE_RING|The number of times the base barrier used the double ring algorithm.|
||OMPI_SPC_BASE_BARRIER_RECURSIVE_DOUBLING|The number of times the base barrier used the recursive doubling algorithm.|
||OMPI_SPC_BASE_BARRIER_BRUCK|The number of times the base barrier used the bruck algorithm.|
||OMPI_SPC_BASE_BARRIER_TWO_PROCS|The number of times the base barrier used the two process algorithm.|
||OMPI_SPC_BASE_BARRIER_LINEAR|The number of times the base barrier used the linear algorithm.|
||OMPI_SPC_BASE_BARRIER_TREE|The number of times the base barrier used the tree algorithm.|
||OMPI_SPC_P2P_MESSAGE_SIZE|This is a bin counter with two subcounters.  The first is messages that are less than or equal to 12288 bytes and the second is those that are larger than 12288 bytes.|
||OMPI_SPC_EAGER_MESSAGES|The number of messages that fall within the eager size.|
||OMPI_SPC_NOT_EAGER_MESSAGES|The number of messages that do not fall within the eager size.|
||OMPI_SPC_QUEUE_ALLOCATION|The amount of memory allocated after runtime currently in use for temporary message queues like the unexpected message queue and the out of sequence message queue.|
change.  On such a system, this counter could be inaccurate since we assume a fixed clock rate.|
||OMPI_SPC_MATCH_QUEUE_TIME|The number of microseconds spent inserting unexpected messages into the unexpected message queue.  Note: The timer used on the back end is in cycles, which could potentially be problematic on a system where the clock frequency can change.  On such a system, this counter could be inaccurate since we assume a fixed clock rate.|
||OMPI_SPC_UNEXPECTED_IN_QUEUE|The number of messages that are currently in the unexpected message queue(s) of an MPI process.|
||OMPI_SPC_OOS_IN_QUEUE|The number of messages that are currently in the out of sequence message queue(s) of an MPI process.|
||OMPI_SPC_MAX_UNEXPECTED_IN_QUEUE|The maximum number of messages that the unexpected message queue(s) within an MPI process contained at once since the last reset of this counter. Note: This counter is reset each time it is read.|
||OMPI_SPC_MAX_OOS_IN_QUEUE|The maximum number of messages that the out of sequence message queue(s) within an MPI process contained at once since the last reset of this counter. Note: This counter is reset each time it is read.|
||OMPI_SPC_BASE_BCAST_LINEAR|The number of times the base broadcast used the linear algorithm.|
||OMPI_SPC_BASE_BCAST_CHAIN|The number of times the base broadcast used the chain algorithm.|
||OMPI_SPC_BASE_BCAST_PIPELINE|The number of times the base broadcast used the pipeline algorithm.|
||OMPI_SPC_BASE_BCAST_SPLIT_BINTREE|The number of times the base broadcast used the split binary tree algorithm.|
||OMPI_SPC_BASE_BCAST_BINTREE|The number of times the base broadcast used the binary tree algorithm.|
||OMPI_SPC_BASE_BCAST_BINOMIAL|The number of times the base broadcast used the binomial algorithm.|
||OMPI_SPC_BASE_REDUCE_CHAIN|The number of times the base reduce used the chain algorithm.|
||OMPI_SPC_BASE_REDUCE_PIPELINE|The number of times the base reduce used the pipeline algorithm.|
||OMPI_SPC_BASE_REDUCE_BINARY|The number of times the base reduce used the binary tree algorithm.|
||OMPI_SPC_BASE_REDUCE_BINOMIAL|The number of times the base reduce used the binomial tree algorithm.|
||OMPI_SPC_BASE_REDUCE_IN_ORDER_BINTREE|The number of times the base reduce used the in order binary tree algorithm.|
||OMPI_SPC_BASE_REDUCE_LINEAR|The number of times the base reduce used the basic linear algorithm.|
||OMPI_SPC_BASE_REDUCE_SCATTER_NONOVERLAPPING|The number of times the base reduce scatter used the nonoverlapping algorithm.|
||OMPI_SPC_BASE_REDUCE_SCATTER_RECURSIVE_HALVING|The number of times the base reduce scatter used the recursive halving algorithm.|
||OMPI_SPC_BASE_REDUCE_SCATTER_RING|The number of times the base reduce scatter used the ring algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_NONOVERLAPPING|The number of times the base allreduce used the nonoverlapping algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_RECURSIVE_DOUBLING|The number of times the base allreduce used the recursive doubling algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_RING|The number of times the base allreduce used the ring algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_RING_SEGMENTED|The number of times the base allreduce used the segmented ring algorithm.|
||OMPI_SPC_BASE_ALLREDUCE_LINEAR|The number of times the base allreduce used the linear algorithm.|
||OMPI_SPC_BASE_SCATTER_BINOMIAL|The number of times the base scatter used the binomial tree algorithm.|
||OMPI_SPC_BASE_SCATTER_LINEAR|The number of times the base scatter used the linear algorithm.|
||OMPI_SPC_BASE_GATHER_BINOMIAL|The number of times the base gather used the binomial tree algorithm.|
||OMPI_SPC_BASE_GATHER_LINEAR_SYNC|The number of times the base gather used the synchronous linear algorithm.|
||OMPI_SPC_BASE_GATHER_LINEAR|The number of times the base gather used the linear algorithm.|
||OMPI_SPC_BASE_ALLTOALL_INPLACE|The number of times the base alltoall used the in-place algorithm.|
||OMPI_SPC_BASE_ALLTOALL_PAIRWISE|The number of times the base alltoall used the pairwise algorithm.|
||OMPI_SPC_BASE_ALLTOALL_BRUCK|The number of times the base alltoall used the bruck algorithm.|
||OMPI_SPC_BASE_ALLTOALL_LINEAR_SYNC|The number of times the base alltoall used the synchronous linear algorithm.|
||OMPI_SPC_BASE_ALLTOALL_TWO_PROCS|The number of times the base alltoall used the two process algorithm.|
||OMPI_SPC_BASE_ALLTOALL_LINEAR|The number of times the base alltoall used the linear algorithm.|
||OMPI_SPC_BASE_ALLGATHER_BRUCK|The number of times the base allgather used the bruck algorithm.|
||OMPI_SPC_BASE_ALLGATHER_RECURSIVE_DOUBLING|The number of times the base allgather used the recursive doubling algorithm.|
||OMPI_SPC_BASE_ALLGATHER_RING|The number of times the base allgather used the ring algorithm.|
||OMPI_SPC_BASE_ALLGATHER_NEIGHBOR_EXCHANGE|The number of times the base allgather used the neighbor exchange algorithm.|
||OMPI_SPC_BASE_ALLGATHER_TWO_PROCS|The number of times the base allgather used the two process algorithm.|
||OMPI_SPC_BASE_ALLGATHER_LINEAR|The number of times the base allgather used the linear algorithm.|
||OMPI_SPC_BASE_BARRIER_DOUBLE_RING|The number of times the base barrier used the double ring algorithm.|
||OMPI_SPC_BASE_BARRIER_RECURSIVE_DOUBLING|The number of times the base barrier used the recursive doubling algorithm.|
||OMPI_SPC_BASE_BARRIER_BRUCK|The number of times the base barrier used the bruck algorithm.|
||OMPI_SPC_BASE_BARRIER_TWO_PROCS|The number of times the base barrier used the two process algorithm.|
||OMPI_SPC_BASE_BARRIER_LINEAR|The number of times the base barrier used the linear algorithm.|
||OMPI_SPC_BASE_BARRIER_TREE|The number of times the base barrier used the tree algorithm.|
||OMPI_SPC_P2P_MESSAGE_SIZE|This is a bin counter with two subcounters.  The first is messages that are less than or equal to 12288 bytes and the second is those that are larger than 12288 bytes.|
||OMPI_SPC_EAGER_MESSAGES|The number of messages that fall within the eager size.|
||OMPI_SPC_NOT_EAGER_MESSAGES|The number of messages that do not fall within the eager size.|
||OMPI_SPC_QUEUE_ALLOCATION|The amount of memory allocated after runtime currently in use for temporary message queues like the unexpected message queue and the out of sequence message queue.|