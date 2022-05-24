Type: ProjectM.Network.StartValueSnapshotsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.StartValueSnapshotsSystem/StartValueSnapshotsJob

	Field: _SnapshotQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RegisterEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NetworkSnapshotTypeValues
		Type: System.Collections.Generic.List`1<ProjectM.Network.NetworkSnapshotType>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _NetworkSnapshotTypeIndexes
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NetworkSnapshotTypes
		Type: Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkSnapshotType>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043ACF0
		Ram Offset 0x18043b8f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043AF70
		Ram Offset 0x18043bb70
		Virtual Method Slot: 9

	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0043B2D0
		Ram Offset 0x18043bed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Network.StartValueSnapshotsSystem/StartValueSnapshotsJob/JobParams
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043AFB0
		Ram Offset 0x18043bbb0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043D7E0
		Ram Offset 0x18043e3e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
