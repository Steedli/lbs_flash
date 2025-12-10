# Flash Operations Guide for Nordic nRF Connect SDK

This guide explains how to implement flash operations in your Nordic nRF Connect SDK application, including configuration, partition setup, and code implementation.

## Table of Contents
1. [Required Kconfig Options](#1-required-kconfig-options)
2. [Adding User Data Partition in PM Static Configuration](#2-adding-user-data-partition-in-pm-static-configuration)
3. [Accessing Flash Partition in Code](#3-accessing-flash-partition-in-code)

---

## 1. Required Kconfig Options

To enable flash operations in your application, you need to add the following Kconfig options to your `prj.conf` file:

### Essential Flash Driver Configuration

```conf
# Enable flash driver
CONFIG_FLASH=y

# Enable flash page layout (required for page-aligned operations)
CONFIG_FLASH_PAGE_LAYOUT=y

# Enable flash map API (required for accessing partitions)
CONFIG_FLASH_MAP=y

# Allow MPU to write to flash memory
CONFIG_MPU_ALLOW_FLASH_WRITE=y
```

### Optional but Recommended Configuration

```conf
# Enable ZMS (Zephyr Memory Storage) for persistent settings
CONFIG_ZMS=y
CONFIG_SETTINGS_ZMS=y

# Enable settings subsystem
CONFIG_SETTINGS=y

# Enable logging for debugging
CONFIG_LOG=y
CONFIG_ASSERT=y
```

### Explanation of Key Options:

- **CONFIG_FLASH=y**: Enables the flash driver subsystem in Zephyr RTOS
- **CONFIG_FLASH_PAGE_LAYOUT=y**: Provides page layout information for flash operations (essential for proper erase/write alignment)
- **CONFIG_FLASH_MAP=y**: Enables the flash map API which allows accessing fixed partitions defined in device tree or partition manager
- **CONFIG_MPU_ALLOW_FLASH_WRITE=y**: Configures the Memory Protection Unit (MPU) to allow write operations to flash memory regions
- **CONFIG_ZMS=y**: Enables Zephyr Memory Storage system for persistent data
- **CONFIG_SETTINGS_ZMS=y**: Uses ZMS backend for settings storage

---

## 2. Adding User Data Partition in PM Static Configuration

The Partition Manager static configuration file defines fixed memory regions for your application. This is particularly important for nRF devices where memory layout must be carefully controlled.

### File Location

For nRF54L15 DK, the file should be named:
```
pm_static_nrf54l15dk_nrf54l15_cpuapp.yml
```

The naming convention is: `pm_static_<board>_<soc>_<cpu>.yml`

### Adding a Custom Storage Partition

Add the following configuration to your PM static file:

```yaml
custom_storage_partition:
  address: 0x122000
  region: flash_primary
  size: 0x5B000
```

### Parameter Explanation:

- **custom_storage_partition**: The name of your partition. This name will be used as a reference in your code and device tree overlays
- **address**: The starting address of the partition in flash memory (hexadecimal)
  - Example: `0x122000` = 1,187,840 bytes from the start of flash
  - Ensure this address doesn't overlap with other partitions (bootloader, application, settings, etc.)
- **region**: Specifies which flash region to use
  - `flash_primary`: Main flash memory region
  - Other options: `flash_secondary`, `sram_primary`, etc.
- **size**: The size of the partition in bytes (hexadecimal)
  - Example: `0x5B000` = 372,736 bytes (364 KB)
  - Must be aligned to flash page boundaries (typically 4KB pages)

### Important Considerations:

1. **Address Alignment**: Ensure the address is aligned to flash page boundaries (usually 4KB = 0x1000)
2. **Size Alignment**: Size should also be page-aligned
3. **No Overlap**: Verify the partition doesn't overlap with:
   - MCUboot bootloader (typically at 0x0)
   - Application code
   - Settings partition
   - Secondary slot (for DFU)
4. **Available Space**: Check total flash size of your device before allocating partitions

### Example Memory Layout for nRF54L15:

```
0x00000000 - 0x00010000: MCUboot (64 KB)
0x00010000 - 0x00122000: Application (1.07 MB)
0x00122000 - 0x0017D000: Custom Storage Partition (364 KB)
0x0017D000 - 0x00180000: Settings (12 KB)
```

---

## 3. Accessing Flash Partition in Code

### Step 1: Include Required Headers

```c
#include <zephyr/drivers/flash.h>
#include <zephyr/storage/flash_map.h>
```

### Step 2: Define Partition Macros

Use the fixed partition API to reference your custom partition:

```c
#define TEST_PARTITION             custom_storage_partition
#define TEST_PARTITION_DEVICE      FIXED_PARTITION_DEVICE(TEST_PARTITION)
#define TEST_FLASH_AREA_OFFSET     FIXED_PARTITION_OFFSET(TEST_PARTITION)
```

**Macro Explanation:**

- **FIXED_PARTITION_DEVICE()**: Gets the device structure for the flash device containing the partition
- **FIXED_PARTITION_OFFSET()**: Returns the absolute offset of the partition within the flash device
- These macros are provided by the flash_map API and resolve at compile time

### Step 3: Implement Flash Write Function

```c
int internal_flash_write_data(uintptr_t offset, const void *data, size_t size)
{
    const struct device *flash_dev = TEST_PARTITION_DEVICE;
    
    printk("Writing to offset = 0x%X, size = %d\n", offset, size);
    
    if (!flash_dev) {
        printk("Flash device not found\n");
        return -ENODEV;
    }
    
    // Write to flash: base offset + relative offset
    int ret = flash_write(flash_dev, TEST_FLASH_AREA_OFFSET + offset, data, size);
    if (ret != 0) {
        printk("Flash write failed at offset 0x%lx, error: %d\n", offset, ret);
        return ret;
    }
    
    printk("Flash write successful\n");
    return size;
}
```

**Function Parameters:**

- **offset**: Relative offset within your custom partition (not absolute flash address)
- **data**: Pointer to the data buffer to write
- **size**: Number of bytes to write

### Step 4: Example Usage

```c
void flash_test_function(void)
{
    uint8_t data_to_write[256] = {0xAA, 0xBB, 0xCC, 0xDD, 0, 10, 0xFF, 0, 0x78};
    
    // Write data to multiple locations in the partition
    for (uint32_t i = 0; i < 30; i++) {
        int ret = internal_flash_write_data(i * 256, data_to_write, sizeof(data_to_write));
        if (ret <= 0) {
            printk("Flash write operation failed\n");
        }
        k_msleep(100);  // Small delay between operations
    }
}
```

### Understanding Address Calculation:

When you call:
```c
internal_flash_write_data(i * 256, data_to_write, sizeof(data_to_write));
```

The actual flash address is calculated as:
```
Absolute Address = TEST_FLASH_AREA_OFFSET + (i * 256)
                 = 0x122000 + (i * 256)
```

**Examples:**
- i=0: Writes to 0x122000
- i=1: Writes to 0x122100
- i=2: Writes to 0x122200
- ...

### Important Flash Operation Notes:

1. **Erase Before Write**: Flash memory must be erased before writing
   ```c
   flash_erase(flash_dev, TEST_FLASH_AREA_OFFSET + offset, size);
   ```

2. **Write Alignment**: Data writes must be aligned to the flash controller's write block size (typically 4 bytes)

3. **Page Erase**: Flash erase operations work on page boundaries (typically 4KB pages)

4. **Read Operations**: Reading from flash:
   ```c
   flash_read(flash_dev, TEST_FLASH_AREA_OFFSET + offset, buffer, size);
   ```

5. **Thread Safety**: Protect flash operations with mutexes in multi-threaded applications

### Complete Example with Erase:

```c
int flash_erase_and_write(uintptr_t offset, const void *data, size_t size)
{
    const struct device *flash_dev = TEST_PARTITION_DEVICE;
    
    if (!flash_dev) {
        return -ENODEV;
    }
    
    // Step 1: Erase the flash area (must be page-aligned)
    int ret = flash_erase(flash_dev, TEST_FLASH_AREA_OFFSET + offset, size);
    if (ret != 0) {
        printk("Flash erase failed: %d\n", ret);
        return ret;
    }
    
    // Step 2: Write data
    ret = flash_write(flash_dev, TEST_FLASH_AREA_OFFSET + offset, data, size);
    if (ret != 0) {
        printk("Flash write failed: %d\n", ret);
        return ret;
    }
    
    return size;
}
```

---

## Additional Resources

### Useful Flash API Functions

```c
// Get flash device parameters
const struct flash_parameters *flash_get_parameters(const struct device *dev);

// Get page information
struct flash_pages_info info;
flash_get_page_info_by_offs(flash_dev, offset, &info);

// Get write block size
size_t write_block_size = flash_get_write_block_size(flash_dev);

// Get flash page count
size_t page_count = flash_get_page_count(flash_dev);
```

### Debugging Tips

1. **Enable Flash Logging**:
   ```conf
   CONFIG_FLASH_LOG_LEVEL_DBG=y
   ```

2. **Check Flash Device**:
   ```c
   if (device_is_ready(flash_dev)) {
       printk("Flash device is ready\n");
   }
   ```

3. **Verify Write Success**:
   ```c
   uint8_t read_buffer[256];
   flash_read(flash_dev, TEST_FLASH_AREA_OFFSET, read_buffer, sizeof(read_buffer));
   // Compare read_buffer with original data
   ```

### Common Error Codes

- **-ENODEV**: Device not found or not ready
- **-EINVAL**: Invalid parameters (e.g., unaligned address)
- **-ENOTSUP**: Operation not supported
- **-EIO**: I/O error during flash operation

---

## Summary

To implement flash operations in Nordic nRF Connect SDK:

1. **Enable Kconfig options** in `prj.conf`:
   - CONFIG_FLASH=y
   - CONFIG_FLASH_PAGE_LAYOUT=y
   - CONFIG_FLASH_MAP=y
   - CONFIG_MPU_ALLOW_FLASH_WRITE=y

2. **Define custom partition** in `pm_static_*.yml`:
   ```yaml
   custom_storage_partition:
     address: 0x122000
     region: flash_primary
     size: 0x5B000
   ```

3. **Access partition in code**:
   - Use `FIXED_PARTITION_DEVICE()` and `FIXED_PARTITION_OFFSET()` macros
   - Calculate addresses as: `PARTITION_OFFSET + relative_offset`
   - Always erase before writing
   - Respect alignment requirements

This approach provides a robust and maintainable way to manage custom flash storage in your Nordic application.

