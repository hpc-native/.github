# HPC-native

Patterns, recipes and reviews for running AI and research service stacks on shared HPC clusters, in the scheduler's own terms.

On a laptop, Docker Compose keeps a stack of services running. On a shared cluster, the batch allocation can do that job: the services start, are checked until they really answer, and are cleaned up inside one job, with nothing extra installed on the cluster.

## Projects

- **[laptop-to-cluster](https://github.com/hpc-native/laptop-to-cluster)** ([laptop-to-cluster.org](https://laptop-to-cluster.org)): move a multi-service stack from Docker Compose on a laptop into one Slurm allocation with Apptainer.

## Contributing

Ran an example at your center, or know what is different there? Open an issue in the project's repository.
