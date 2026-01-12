# PoCX Plotter Disk Space Detection Fix

## Problem
The pocx_plotter was incorrectly reporting available disk space on macOS, especially for external APFS volumes. This caused the plotter to fail with "Insufficient disk space" errors even when sufficient space was available.

## Changes Made

### 1. Added `--skip-disk-check` Flag (Immediate Workaround)
A new command-line flag `--skip-disk-check` has been added to bypass disk space validation entirely.

**Usage:**
```bash
./target/release/pocx_plotter \
  -i tpocx1qcdtfqpds0pnl8ucyujd8xg3gx0ek9zd5m5ftjq \
  -p /Volumes/testplot/honsecash_plots \
  -w 10000 \
  --skip-disk-check
```

**Files Modified:**
- `pocx_plotter/src/plotter.rs`: Added `skip_disk_check` field to `PlotterTask` struct
- `pocx_plotter/src/main.rs`: Added CLI flag and wired it to the PlotterTask
- `pocx_plotter/src/lib.rs`: Added `skip_disk_check` to `PlotterTaskBuilder` and setter method

### 2. Improved Disk Space Detection for Unix/macOS
The disk space detection now uses native `statfs` system call on Unix/macOS systems, which provides more accurate results for external volumes and APFS filesystems.

**Technical Details:**
- Uses `libc::statfs()` directly for accurate disk space calculation
- Falls back to `fs2::available_space()` if statfs fails
- Calculates available space as: `f_bavail * f_bsize`
- Maintains 2MB cushion for filesystem overhead

**Files Modified:**
- `pocx_plotter/src/utils.rs`: Rewrote `free_disk_space()` function for Unix systems

## Building the Fixed Version

```bash
cd pocx_plotter_fix
cargo build --release
```

The compiled binary will be at: `target/release/pocx_plotter`

## Testing

### Option 1: Use the skip-disk-check flag (Quick Fix)
```bash
./target/release/pocx_plotter \
  -i <your-address> \
  -p <your-plot-path> \
  -w <warps> \
  --skip-disk-check
```

### Option 2: Test improved disk space detection
Simply run without the flag - the improved detection should now report correct disk space:
```bash
./target/release/pocx_plotter \
  -i <your-address> \
  -p <your-plot-path> \
  -w <warps>
```

## Important Notes

### About the `-w` Parameter
The `-w` parameter specifies how many warps to plot, where **1 warp = 1 GiB**.
- Your command used `-w 10000`, which requires **~10 TB** of disk space
- If you only have 2.3 TB available, use `-w 2000` or less
- Formula: `warps_needed = (available_TB * 1000)`

### Example for Your Case
With 2.3 TB available:
```bash
./target/release/pocx_plotter \
  -i tpocx1qcdtfqpds0pnl8ucyujd8xg3gx0ek9zd5m5ftjq \
  -p /Volumes/testplot/honsecash_plots \
  -w 2000
```

Or with skip-disk-check if you know you have more space than detected:
```bash
./target/release/pocx_plotter \
  -i tpocx1qcdtfqpds0pnl8ucyujd8xg3gx0ek9zd5m5ftjq \
  -p /Volumes/testplot/honsecash_plots \
  -w 10000 \
  --skip-disk-check
```

## Files Changed

- `pocx_plotter/src/plotter.rs` - Added skip_disk_check field and checks
- `pocx_plotter/src/main.rs` - Added CLI flag
- `pocx_plotter/src/lib.rs` - Added builder support
- `pocx_plotter/src/utils.rs` - Improved disk space detection using statfs

## Contributing Back

To contribute these changes back to the pocx project:

1. Fork the pocx repository on GitHub
2. Apply these patches to your fork
3. Create a pull request with the changes
4. Explain the disk space detection issue on macOS

## License
These changes maintain the MIT license of the original pocx project.
