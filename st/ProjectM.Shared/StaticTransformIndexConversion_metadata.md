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
		File Offset 0x00BD9930
		Ram Offset 0x180bda530
		Virtual Method Slot: 13

	Method: FindStaticTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD9520
		Ram Offset 0x180bda120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: staticTransforms
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: AddConversionEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD92A0
		Ram Offset 0x180bd9ea0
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
		File Offset 0x0200F440
		Ram Offset 0x182010040
		Virtual Method Slot: 65535

	Method: TryGetStaticTransformIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BDA0B0
		Ram Offset 0x180bdacb0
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
		File Offset 0x00BDA160
		Ram Offset 0x180bdad60
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
