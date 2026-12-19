# Class Lab

**Set Docker's memory limit.** Docker Desktop → *Settings* → *Resources* → *Memory*.
Use **10 to 12 GB** on a 16 GB laptop. That should be about **75% of your
laptop's RAM** instead of the default 50%. [Click Here](0_setup_instructions/3_docker_memory_limit.md)
for instructions on how to set Docker's memory limit.

Run the following from the repository's root directory to recursively fix
Windows line endings and set execute permission on every `.sh` file in the
repository:

```bash
find . -type f -name "*.sh" -not -path "./.git/*" -exec sed -i 's/\r$//' {} + -exec chmod u+x {} +
```

- ``find .`` searches the current folder and every subfolder at all depths.
- ``-type f -name "*.sh"`` matches regular files ending in `.sh`.
- ``-not -path "./.git/*"`` skips Git's internal directory.
- ``-exec ... {} +`` passes the matched files to `sed`, then to `chmod`, in
  batches. It handles paths containing spaces correctly.
