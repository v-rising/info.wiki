Type: ProjectM.ManagedDataRegistry:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _DataLookupMap
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey,System.Object>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004B1F80
		Ram Offset 0x1804b2b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataLookupMap
			Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey, System.Object>
			Default Value: 
	Method: TryGet:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01B5E7E0
		Ram Offset 0x181b5f3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: GetOrDefault:
		Accessibility: Public
		Return Type: T
		File Offset 0x01B5E6D0
		Ram Offset 0x181b5f2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: defaultValue
			Type: T
			Default Value: 