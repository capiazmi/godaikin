# Changelog

## 0.8.1

- Fixed five-speed readback when the local adapter omits `Set_FanExtend`. With **Cloud sensors** enabled, Home Assistant uses a recent cloud reading when its primary fan code matches the local code.
- Leave ambiguous fan speeds unknown when a matching cloud reading is unavailable. Commands still go directly to the unit over the LAN.
- Verified on a V1.2.4 adapter that cloud status distinguishes speeds 1 and 2 and speeds 4 and 5. Added automated coverage for ambiguous readback and local control during a cloud outage.

## Earlier releases

See the [upstream release history](https://github.com/smurmann/godaikin/releases).
