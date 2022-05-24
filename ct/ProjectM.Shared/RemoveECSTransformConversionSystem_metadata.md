Type: ProjectM.RemoveECSTransformConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Static Field: ComponentsToRemove
		Type: Unity.Entities.ComponentTypes
		Offset in Defining Type: 0x74D80BC
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BDB680
		Ram Offset 0x182bdc880
		Virtual Method Slot: 13

	Method: RemoveTranform:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BDBA80
		Ram Offset 0x182bdcc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: UnityEngine.Component
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BDBD70
		Ram Offset 0x182bdcf70
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__1_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BDBD30
		Ram Offset 0x182bdcf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuidComponent
			Type: ProjectM.PrefabGuidComponent
			Default Value: 
	Method: <OnUpdate>b__1_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BDBD60
		Ram Offset 0x182bdcf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: removeComponent
			Type: ProjectM.RemoveECSTransform
			Default Value: 
	Method: <OnUpdate>b__1_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BDBD60
		Ram Offset 0x182bdcf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
