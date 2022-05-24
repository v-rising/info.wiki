Type: ProjectM.Sequencer.MaterialChangeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry

	Field: _MaterialEntries
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MaterialChangeSystem_Hybrid
		Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MaterialChangeSystem_Dots
		Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetMaterialEntries:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry>
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EFFA60
		Ram Offset 0x182f00c60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EFFB30
		Ram Offset 0x182f00d30
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EFFB70
		Ram Offset 0x182f00d70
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
