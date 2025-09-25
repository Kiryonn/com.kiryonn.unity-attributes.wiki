Makes it possible to modify an abstract field reference by choosing its concrete type. Also works with generic types.

Note: Needs [SerializeReference](https://docs.unity3d.com/ScriptReference/SerializeReference.html) to work.

## Usable on
- `field`
## Usage example
Expose a `List<Enemy>` when Enemy is abstract. Maybe you'd want a `Goblin<T> where T : Element`, thus instancing `Goblin<Mind>` is possible.

```cs
using UnityEngine;
using Kiryonn.UnityAttributes;

public abstract class AbstractType { }

[CreateAssetMenu(fileName = "DataSO", menuName = "Tests/DataSO")]
public class DataSO : ScriptableObject
{
	[SerializeReference, SerializeAbstractField]
	public AbstractType AbstractField;
}
```

Works with everything below
```cs
using System;

[Serializable]
public class ConcreteType : AbstractType
{
	public int IntField;
}

[Serializable]
public class GenericType<T> : AbstractType
{
	public T UnconstrainedField;
}

[Serializable]
public class GenericTypeConstrained<T> : AbstractType where T : ScriptableObject
{
	public T ConstrainedField;
}

[Serializable]
public class GenericTypeMultipleArgs<T1, T2> : AbstractType
{
	public T1 T1Field;
	public T2 T2Field;
}
```
