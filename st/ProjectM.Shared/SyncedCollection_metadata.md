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
		File Offset 0x01C74DF0
		Ram Offset 0x181c759f0
		Virtual Method Slot: 65535

	Method: ContainsComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C746A0
		Ram Offset 0x181c752a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: ToCombinedList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.SyncedComponent>
		File Offset 0x01C74B50
		Ram Offset 0x181c75750
		Virtual Method Slot: 65535

	Method: ToCombinedTypeHashSet:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<System.Type>
		File Offset 0x01C74BA0
		Ram Offset 0x181c757a0
		Virtual Method Slot: 65535

	Method: GetSimulated:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: GetIncluded:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent>
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: GetExcluded:
		Accessibility: Public
		Return Type: System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent>
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: Include:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033F8570
		Ram Offset 0x1833f9170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSource
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: WillBeSimulated:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004023C0
		Ram Offset 0x180402fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSource
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: Exclude:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033F8450
		Ram Offset 0x1833f9050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSource
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: CreateSyncedComponent:
		Accessibility: Private
		Return Type: ProjectM.SyncedComponent
		File Offset 0x033EE020
		Ram Offset 0x1833eec20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: ProjectM.StunlockBehaviour
			Default Value: 
	Method: Combine:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent>
		File Offset 0x01C745A0
		Ram Offset 0x181c751a0
		Virtual Method Slot: 65535

	Method: GetSnapshotIdentifier:
		Accessibility: Public
		Return Type: ProjectM.NetworkSnapshotIdentifier
		File Offset 0x01C74790
		Ram Offset 0x181c75390
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C74D20
		Ram Offset 0x181c75920
		Virtual Method Slot: 65535
