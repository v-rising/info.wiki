Type: ProjectM.Sequencer.MaterialPropertySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.MaterialPropertySystem/Entry

	Field: _MaterialPropertySystem_Hybrid
		Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MaterialPropertySystem_Dots
		Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SequencerEntityAssociationSystem
		Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Entries
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetEntries:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry>
		File Offset 0x01F9AAD0
		Ram Offset 0x181f9bcd0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02F02A40
		Ram Offset 0x182f03c40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02F02B50
		Ram Offset 0x182f03d50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02F02B90
		Ram Offset 0x182f03d90
		Virtual Method Slot: 13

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
