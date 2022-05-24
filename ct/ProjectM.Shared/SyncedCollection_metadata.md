Type: ProjectM.SyncedCollection:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.SyncedCollection/<>c__DisplayClass5_0
		ProjectM.SyncedCollection/<>c
		ProjectM.SyncedCollection/<>c__DisplayClass15_0
		ProjectM.SyncedCollection/<>c__DisplayClass15_1

	Field: _included
		Type: System.Collections.Generic.List`1<ProjectM.SyncedComponent>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _excluded
		Type: System.Collections.Generic.List`1<ProjectM.SyncedComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _simulated
		Type: System.Collections.Generic.List`1<ProjectM.SyncedComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036FE070
		Ram Offset 0x1836ff270
		Virtual Method Slot: 65535

	Method: ContainsComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036FD920
		Ram Offset 0x1836feb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: ToCombinedList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.SyncedComponent>
		File Offset 0x036FDDD0
		Ram Offset 0x1836fefd0
		Virtual Method Slot: 65535

	Method: ToCombinedTypeHashSet:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<System.Type>
		File Offset 0x036FDE20
		Ram Offset 0x1836ff020
		Virtual Method Slot: 65535

	Method: GetSimulated:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: GetIncluded:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent>
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: GetExcluded:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent>
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: Include:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D94280
		Ram Offset 0x181d95480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSource
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: WillBeSimulated:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D9AB20
		Ram Offset 0x181d9bd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSource
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: Exclude:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D94160
		Ram Offset 0x181d95360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSource
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: CreateSyncedComponent:
		Accessibility: Private
		Return Type: ProjectM.SyncedComponent
		File Offset 0x01D89D30
		Ram Offset 0x181d8af30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: Combine:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent>
		File Offset 0x036FD820
		Ram Offset 0x1836fea20
		Virtual Method Slot: 65535

	Method: GetSnapshotIdentifier:
		Accessibility: Public
		Return Type: ProjectM.NetworkSnapshotIdentifier
		File Offset 0x036FDA10
		Ram Offset 0x1836fec10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036FDFA0
		Ram Offset 0x1836ff1a0
		Virtual Method Slot: 65535
