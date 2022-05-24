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
		File Offset 0x0267B3F0
		Ram Offset 0x18267bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instantiateFunc
			Type: System.Func`2<TKey, UnityEngine.GameObject>
			Default Value: 
	Method: Preallocate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0267B090
		Ram Offset 0x18267bc90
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
		File Offset 0x0267ADF0
		Ram Offset 0x18267b9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: ReturnInstance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0267B1D0
		Ram Offset 0x18267bdd0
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
		File Offset 0x0267B060
		Ram Offset 0x18267bc60
		Virtual Method Slot: 65535

	Method: InstancesForKey:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<UnityEngine.GameObject>
		File Offset 0x0267B030
		Ram Offset 0x18267bc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: DestroyInstancesForKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0267A7B0
		Ram Offset 0x18267b3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: DestroyInstances:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0267A8D0
		Ram Offset 0x18267b4d0
		Virtual Method Slot: 65535
