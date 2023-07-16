Having many `px-repack` processes can be problematic, especially on Kubernetes + CRI-O where a PID limit may be enforced.

Files open by `px-repack` can be read by this command:

```shell
ps -C px-repack -o pid= \
  | xargs -I _ sh -c "readlink /proc/_/fd/*" \
  | grep -F /home/dicom
```