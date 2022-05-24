Type: ProjectM.StaticTransformIndexConversion:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Nested Types:
		ProjectM.StaticTransformIndexConversion/SortableStaticTransform
		ProjectM.StaticTransformIndexConversion/StaticTransformLookup

	Field: _RequiredTypes
		Type: System.Collections.Generic.List`1<System.Type>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: NetworkedIndexLookup
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,ProjectM.StaticTransformIndexConversion/StaticTransformLookup>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022BD080
		Ram Offset 0x1822be280
		Virtual Method Slot: 13

	Method: FindStaticTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022BCC70
		Ram Offset 0x1822bde70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: staticTransforms
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: AddConversionEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022BC9F0
		Ram Offset 0x1822bdbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: staticTransforms
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: componentType
			Type: System.Type
			Default Value: 
	Method: RegisterTransformLookupType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019547B0
		Ram Offset 0x1819559b0
		Virtual Method Slot: 65535

	Method: TryGetStaticTransformIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022BD800
		Ram Offset 0x1822bea00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: transformIndex
			Type: ProjectM.StaticTransformIndex
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BD8B0
		Ram Offset 0x1822beab0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
