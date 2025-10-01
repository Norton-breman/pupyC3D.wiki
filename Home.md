Welcome to the pupyC3D wiki!
Here is a basic documentation

# pupyC3D API Reference

Complete API documentation for the pupyC3D library.

## Table of Contents
- [C3DFile Class](#c3dfile-class)
- [ParameterGroup Class](#parametergroup-class)
- [Parameter Class](#parameter-class)
- [ProcStream Class](#procstream-class)
- [Constants and Enums](#constants-and-enums)
- [Exceptions](#exceptions)

---

## C3DFile Class

Main class for reading and writing C3D files.

### Constructor

```python
C3DFile(filename=None)
```

**Parameters:**
- `filename` (str, optional): Path to C3D file to load immediately

**Example:**
```python
# Create empty C3D file
c3d = C3DFile()

# Load existing file
c3d = C3DFile('motion_data.c3d')
```

### Properties

#### Header Properties

| Property | Type | Description |
|----------|------|-------------|
| `point_count` | int | Number of 3D points/markers |
| `analog_count` | int | Number of analog channels |
| `frame_count` | int | Total number of frames |
| `frame_rate` | float | Sampling rate in Hz |
| `first_frame` | int | First frame number (usually 1) |
| `last_frame` | int | Last frame number |
| `max_gap` | int | Maximum interpolation gap |
| `scale` | float | Scale factor for 3D data |
| `data_start` | int | Start block of data section |
| `analog_samples_per_frame` | int | Analog samples per 3D frame |

#### Data Properties

| Property | Type | Description |
|----------|------|-------------|
| `groups` | dict | Dictionary of parameter groups |
| `processor_type` | int | Processor format (84=Intel, 85=DEC, 86=MIPS) |

### Methods

#### File I/O Methods

##### `read_file(filename)`

Load a C3D file from disk.

**Parameters:**
- `filename` (str): Path to C3D file

**Returns:**
- None

**Raises:**
- `FileNotFoundError`: If file doesn't exist
- `ValueError`: If file format is invalid

**Example:**
```python
c3d = C3DFile()
c3d.read_file('walking_trial.c3d')
```

##### `write(filename, overwrite=False)`

Save C3D file to disk.

**Parameters:**
- `filename` (str): Output file path
- `overwrite` (bool, optional): Overwrite existing file. Default: False

**Returns:**
- None

**Raises:**
- `FileExistsError`: If file exists and overwrite=False
- `IOError`: If write operation fails

**Example:**
```python
c3d.write('output.c3d', overwrite=True)
```

#### Parameter Group Methods

##### `get_parameter_group(name_or_id)`

Retrieve parameter group by name or ID.

**Parameters:**
- `name_or_id` (str or int): Group name or numeric ID

**Returns:**
- `ParameterGroup` or `None`: Parameter group object

**Example:**
```python
point_group = c3d.get_parameter_group('POINT')
trial_group = c3d.get_parameter_group(1)  # By ID
```

##### `add_parameter_group(name)`

Create new parameter group.

**Parameters:**
- `name` (str): Group name

**Returns:**
- `ParameterGroup`: New parameter group object

**Example:**
```python
custom_group = c3d.add_parameter_group('CUSTOM')
```

##### `remove_parameter_group(name_or_id)`

Remove parameter group.

**Parameters:**
- `name_or_id` (str or int): Group name or ID

**Returns:**
- bool: True if removed successfully

**Example:**
```python
success = c3d.remove_parameter_group('UNUSED_GROUP')
```

#### Data Access Methods

##### `get_point_names()`

Get list of all 3D point/marker labels.

**Returns:**
- `list`: List of point names

**Example:**
```python
markers = c3d.get_point_names()
print(f"Found {len(markers)} markers: {markers}")
```

##### `get_analog_names()`

Get list of analog channel names.

**Returns:**
- `list`: List of analog channel names

**Example:**
```python
channels = c3d.get_analog_names()
print(f"Analog channels: {channels}")
```

##### `get_point_data(point_name)`

Get 3D coordinate data for a specific point.

**Parameters:**
- `point_name` (str): Name of the point/marker

**Returns:**
- `numpy.ndarray`: Array of shape (frames, 4) containing [X, Y, Z, residual/camera_count]

**Example:**
```python
heel_data = c3d.get_point_data('RHEE')
x_coords = heel_data[:, 0]  # X coordinates
y_coords = heel_data[:, 1]  # Y coordinates  
z_coords = heel_data[:, 2]  # Z coordinates
residuals = heel_data[:, 3]  # Residuals or camera count
```

##### `get_points_data(point_names)`

Get 3D coordinate data for multiple points.

**Parameters:**
- `point_names` (list): List of point names

**Returns:**
- `numpy.ndarray`: Array of shape (frames, points, 4)

**Example:**
```python
leg_markers = ['RHEE', 'RTOE', 'RANK', 'RKNE']
leg_data = c3d.get_points_data(leg_markers)
# Shape: (frames, 4_markers, 4_coordinates)
```

##### `get_analog_data(channel_name)`

Get analog data for a specific channel.

**Parameters:**
- `channel_name` (str): Name of analog channel

**Returns:**
- `numpy.ndarray`: 1D array of analog values

**Example:**
```python
force_data = c3d.get_analog_data('Force.Fx1')
```

---

## ParameterGroup Class

Container for related parameters in C3D files.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | str | Group name |
| `description` | str | Group description |
| `group_id` | int | Numeric group identifier |
| `parameters` | dict | Dictionary of parameters |

### Methods

##### `add_parameter(name)`

Create new parameter in group.

**Parameters:**
- `name` (str): Parameter name

**Returns:**
- `Parameter`: New parameter object

**Example:**
```python
point_group = c3d.get_parameter_group('POINT')
labels_param = point_group.add_parameter('LABELS')
```

##### `get_parameter(name)`

Get parameter by name.

**Parameters:**
- `name` (str): Parameter name

**Returns:**
- `Parameter` or `None`: Parameter object

**Example:**
```python
labels_param = point_group.get_parameter('LABELS')
if labels_param:
    print(f"Labels: {labels_param.value}")
```

##### `remove_parameter(name)`

Remove parameter from group.

**Parameters:**
- `name` (str): Parameter name

**Returns:**
- bool: True if removed successfully

##### `get_size()`

Calculate total size of parameter group in bytes.

**Returns:**
- int: Size in bytes

---

## Parameter Class

Individual parameter with typed data.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | str | Parameter name |
| `description` | str | Parameter description |
| `group_id` | int | Parent group ID |
| `data_type` | int | Data type code |
| `value` | various | Parameter value(s) |

### Data Type Codes

| Code | Type | Description |
|------|------|-------------|
| -1 | String | Character data |
| 1 | int8 | Signed 8-bit integer |
| 2 | uint16 | Unsigned 16-bit integer |
| 4 | float32 | IEEE 754 single precision float |

### Methods

##### `get_size()`

Calculate parameter size in bytes.

**Returns:**
- int: Size in bytes

### Value Assignment Examples

```python
# String parameter
param.value = "millimeters"
param.data_type = -1

# Integer parameter
param.value = np.array([1, 2, 3])
param.data_type = 2

# Float parameter  
param.value = np.array([100.0])
param.data_type = 4

# Multi-dimensional array
param.value = np.array([['MARKER1', 'MARKER2', 'MARKER3']])
param.data_type = -1
```

---

## ProcStream Class

Low-level binary stream processor for reading/writing C3D data.

### Constructor

```python
ProcStream(handle)
```

**Parameters:**
- `handle`: File handle opened in binary mode

### Reading Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `get_int8()` | int | Read signed 8-bit integer |
| `get_uint8()` | int | Read unsigned 8-bit integer |
| `get_int16()` | int | Read signed 16-bit integer |
| `get_uint16()` | int | Read unsigned 16-bit integer |
| `get_float()` | float | Read 32-bit float |
| `get_string(length)` | str | Read string of specified length |

### Writing Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `write_int8(value)` | int | Write signed 8-bit integer |
| `write_uint8(value)` | int | Write unsigned 8-bit integer |
| `write_int16(value)` | int | Write signed 16-bit integer |
| `write_uint16(value)` | int | Write unsigned 16-bit integer |
| `write_float(value)` | float | Write 32-bit float |
| `write_string(value)` | str | Write string |

---

## Constants and Enums

### Processor Types

```python
PROCESSOR_INTEL = 84  # Intel/x86 format
PROCESSOR_DEC = 85    # DEC format  
PROCESSOR_MIPS = 86   # MIPS format
```

### Common Parameter Groups

- `POINT`: 3D point/marker information
- `ANALOG`: Analog channel information
- `TRIAL`: Trial/experiment metadata
- `SUBJECTS`: Subject information
- `FORCE_PLATFORM`: Force platform data

### Common Parameters

#### POINT Group
- `LABELS`: Point/marker names
- `DESCRIPTIONS`: Point descriptions
- `UNITS`: Position units (usually "mm")
- `RATE`: Sampling rate
- `FRAMES`: Frame count
- `DATA_START`: Data start frame
- `SCALE`: Scale factor

#### ANALOG Group
- `LABELS`: Analog channel names
- `DESCRIPTIONS`: Channel descriptions  
- `UNITS`: Measurement units
- `RATE`: Analog sampling rate
- `OFFSET`: DC offset values
- `SCALE`: Scale factors

---

## Exceptions

The library may raise standard Python exceptions:

- `FileNotFoundError`: C3D file not found
- `ValueError`: Invalid parameter values or file format
- `IOError`: File I/O errors
- `MemoryError`: Insufficient memory for large files
- `KeyError`: Missing parameter or group names

### Error Handling Example

```python
try:
    c3d = C3DFile('data.c3d')
    markers = c3d.get_point_names()
except FileNotFoundError:
    print("C3D file not found")
except ValueError as e:
    print(f"Invalid file format: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```