# Description of the Cisa-Calc Cluster

**Cisa-Calc** is a cluster of three computers (**Cisa-Calc1**, **Cisa-Calc2**, and **Cisa-Calc3**) running Debian Linux 12.

## Job Management

Jobs are allocated and executed using the **SLURM** resource manager.

## Shared Storage

A disk partition is shared among the three computers through **NFS** in order to provide a common space for the jobs distributed on them by **SLURM**.

## Cluster Roles

- **Cisa-Calc3** runs the SLURM servers:
  - `slurmctld`
  - `slurmdbd`
- **Cisa-Calc3** hosts the NFS share.
- All three machines (**Cisa-Calc1**, **Cisa-Calc2**, and **Cisa-Calc3**) act as SLURM nodes by running the `slurmd` worker.

## System Requirements

SLURM and NFS require that the UID and GID are the same among all machines. Also, a strict synchronization of the computers clock is required by the MUNGE authentication system used by SLURM.

---


## Detailed Specifications of the Cluster Elements

- **[Specifications](https://github.com/Affect-Learning-Decisions-Lab/LabGuide/wiki/Cisa‐calc-specifications)**
- **[User Guide](https://github.com/Affect-Learning-Decisions-Lab/LabGuide/wiki/Cisa‐calc:-user-guide)**
- **[Project Folder Structure](https://github.com/Affect-Learning-Decisions-Lab/LabGuide/wiki/Project_folder_structure)**
- **[Admin Guide](https://github.com/Affect-Learning-Decisions-Lab/LabGuide/wiki/Cisa‐calc:-admin-guide)**
