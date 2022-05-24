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
		File Offset 0x01BA59B0
		Ram Offset 0x181ba65b0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BA5B20
		Ram Offset 0x181ba6720
		Virtual Method Slot: 13

	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA5E20
		Ram Offset 0x181ba6a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob/JobParams
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
