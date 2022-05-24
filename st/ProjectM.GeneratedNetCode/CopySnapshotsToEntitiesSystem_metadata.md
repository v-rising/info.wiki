Type: ProjectM.Network.CopySnapshotsToEntitiesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.CopySnapshotsToEntitiesSystem/CopySnapshotsToGameplay

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CopySnapshotsFromTheseEntities
		Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetCopySnapshotsFromTheseEntities:
		Accessibility: Assembly
		Return Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
		File Offset 0x00EA9F70
		Ram Offset 0x180eaab70
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F6BD0
		Ram Offset 0x1812f77d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F6CA0
		Ram Offset 0x1812f78a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F6D00
		Ram Offset 0x1812f7900
		Virtual Method Slot: 13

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
