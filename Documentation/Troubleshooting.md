# Troubleshooting

## VMs could not ping each other
- **Symptom:** "Destination host unreachable."
- **Cause:** the server's network adapter was set to NAT.
- **Fix:** switched it to Bridged Adapter and pinged again.

## Ubuntu disk was full
- **Symptom:** the root partition was at 100%.
- **Cause:** the 23 GB virtual disk was too small.
- **Fix:** enlarged the disk to 60 GB in VirtualBox, then grew the partition and file system.

  ```bash
  sudo parted /dev/sda resizepart 2 100%
  sudo resize2fs /dev/sda2
  ```

  Check your own device and partition numbers with `lsblk` first.

## Agent download failed
- **Symptom:** the domain controller could not resolve `packages.wazuh.com`.
- **Cause:** its DNS server could not resolve public names.
- **Fix:** added a DNS forwarder, cleared the cache and tested.

  ```powershell
  Add-DnsServerForwarder -IPAddress 8.8.8.8
  Clear-DnsClientCache
  Resolve-DnsName packages.wazuh.com
  ```
