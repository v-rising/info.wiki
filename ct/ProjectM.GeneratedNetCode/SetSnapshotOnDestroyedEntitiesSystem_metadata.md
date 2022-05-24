Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob

	Field: _DestroyQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03699910
		Ram Offset 0x18369ab10
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03699A80
		Ram Offset 0x18369ac80
		Virtual Method Slot: 13

	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03699D80
		Ram Offset 0x18369af80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob/JobParams
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
