Type: ProjectM.Sequencer.SequenceNodeOverride:
	Base Class: 
		System.Object

	Interfaces:

	Field: NodeGuid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: UseOverride
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UseDuration_Override
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: Duration_Override
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _Version
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <CurrentVersion>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 4

	Method: ValidateVersion:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CD39C0
		Ram Offset 0x184cd45c0
		Virtual Method Slot: 65535

	Method: SetCurrentVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CD3990
		Ram Offset 0x184cd4590
		Virtual Method Slot: 65535

	Method: GetHashFromObjectIfNotNull:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x0265B730
		Ram Offset 0x18265c330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: OnVersionChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: AddGameObjectReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: references
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
