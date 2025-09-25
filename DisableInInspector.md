Makes a field read-only in the Inspector.

## Use On
`field`

## Usage example
Disabling an ID field set by a manager script — you might want to view or copy it but prevent modification to avoid bugs.

Code example
```cs
using System;
using Kiryonn.UnityAttributes;

[Serializable]
public class MyClass
{
	[DisableInInspector]
	public string ID;
}
```