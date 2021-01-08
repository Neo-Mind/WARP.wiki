# IPrefix

**IPrefix** class is a representation of the various Instruction prefixes. All the known prefixes have already been created as objects using this class.  
So you do not usually create new instances of this class.

## Table of Contents

- [Available Objects](#available-objects)
- [Properties](#properties)
- [Functions](#functions)

## Available Objects

| Name     | Description                                             |
| :------- | :------------------------------------------------------ |
| **CS**   | Segment override to Code Segment                        |
| **DS**   | Segment override to Data Segment                        |
| **ES**   | Segment override to Extra Segment                       |
| **FS**   | Segment override to General Segment 1                   |
| **GS**   | Segment override to General Segment 2                   |
| **SS**   | Segment override to Stack Segment                       |
| **OPCH** | OPerand size CHange - 32bit to 16, 64bit to 128 etc.    |
| **AD16** | ADdress override to 16bit.<br>Also used in float instructions for converting to lower size |
| **LOCK** | Repeat/LOCK to grant exclusive use of all shared memory |
| **REPE** | String manipulation - Repeat string operation           |
| **REPN** | String manipulation - Repeat string operation           |

## Properties
All the objects listed above contain the following properties.

| Property name | Description |
| ------------- | ----------- |
| **`Value`**   | The underlying byte code as hex. |

In addition the **IPrefix** class itself has a **List** member containing all the **Value**s. This is used by [Instr] class.

## Functions
All the objects have these functions as well.

- **\<obj\>.equals(ipre)**  
  *Checks whether the current prefix is the same as the one specified.*  
  <br>

- **\<obj\>.toString()**  
  *Override for toString for returning the underlying **Value**. Used by the [Instr] class.*
  <br>

[Instr]: Instr