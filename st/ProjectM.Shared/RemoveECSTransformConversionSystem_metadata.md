Type: ProjectM.RemoveECSTransformConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Static Field: ComponentsToRemove
		Type: Unity.Entities.ComponentTypes
		Offset in Defining Type: 0x2F970
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01211D40
		Ram Offset 0x181212940
		Virtual Method Slot: 13

	Method: RemoveTranform:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01212140
		Ram Offset 0x181212d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: UnityEngine.Component
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01212430
		Ram Offset 0x181213030
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__1_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012123F0
		Ram Offset 0x181212ff0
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
		File Offset 0x01212420
		Ram Offset 0x181213020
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
		File Offset 0x01212420
		Ram Offset 0x181213020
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
