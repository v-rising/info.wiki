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
		File Offset 0x01532A90
		Ram Offset 0x181533690
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C2DD90
		Ram Offset 0x184c2e990
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C2DEA0
		Ram Offset 0x184c2eaa0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C2DEE0
		Ram Offset 0x184c2eae0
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
