Type: ProjectM.CustomWorld:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		ProjectM.CustomWorld/ParentedSystem

	Field: ParentWorld
		Type: Unity.Entities.World
		Offset in Defining Type: 0x10
		Has Default: False

	Field: World
		Type: Unity.Entities.World
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ParentedSystems
		Type: System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CatchIncorrectDestroy
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CE930
		Ram Offset 0x1813cf530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: parentWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: AddTickedSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CE560
		Ram Offset 0x1813cf160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentTickGroup
			Type: Unity.Entities.ComponentSystemGroup
			Default Value: 
		Parameter 1:
			Name: tickedSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: UnhookWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CE6A0
		Ram Offset 0x1813cf2a0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CE600
		Ram Offset 0x1813cf200
		Virtual Method Slot: 4
