Welcome to the u-bmc wiki!

# Tips & Tricks

## Calling gRPC inside the simulator

When developing in the simulator it is useful to be able to do gRPC calls since NC-SI is not implemented in QEMU in any meaningful manner.

Due to https://github.com/u-root/u-root/issues/936 this is a bit complicated, but doable.

1. Patch your Makefile to include `github.com/fullstorydev/grpcurl/cmd/grpcurl` in the initramfs.
1. Run `rm -fr ~/go/src/github.com/u-root/u-root/vendor/google.golang.org/grpc/` to work around the issue above.
1. Compile.

Now you should be able to call gRPC calls from inside the simulator console:
```
~# grpcurl -d '{"fan": 0, "mode": "FAN_MODE_PERCENTAGE", "percentage": 50}' -plaintext 127.0.0.1:80 bmc.ManagementService.SetFan
{
  
}
~# cat /sys/class/hwmon/hwmon0/pwm1
127
```

For more details about the grpcurl tool, see https://github.com/fullstorydev/grpcurl.
