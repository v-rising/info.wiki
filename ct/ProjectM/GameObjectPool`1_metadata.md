Type: ProjectM.Presentation.Trails.GameObjectPool`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: _FreeObjectsPerPrefab
		Type: System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _InstantiatePrefabFunc
		Type: System.Func`2<TKey,UnityEngine.GameObject>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E4EA0
		Ram Offset 0x1842e60a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instantiateFunc
			Type: System.Func`2<TKey, UnityEngine.GameObject>
			Default Value: 
	Method: Preallocate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E4B40
		Ram Offset 0x1842e5d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: GetInstance:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x042E48D0
		Ram Offset 0x1842e5ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: ReturnInstance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E4C80
		Ram Offset 0x1842e5e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: instance
			Type: UnityEngine.GameObject
			Default Value: 
	Method: Keys:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<TKey>
		File Offset 0x01C5F7A0
		Ram Offset 0x181c609a0
		Virtual Method Slot: 65535

	Method: InstancesForKey:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<UnityEngine.GameObject>
		File Offset 0x042E4B10
		Ram Offset 0x1842e5d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: DestroyInstancesForKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E4290
		Ram Offset 0x1842e5490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: DestroyInstances:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042E43B0
		Ram Offset 0x1842e55b0
		Virtual Method Slot: 65535
