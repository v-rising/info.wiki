Type: ProjectM.Sequencer.AdditionalMaterialSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.AdditionalMaterialSystem/MaterialEntry

	Field: _MaterialEntries
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialSystem/MaterialEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AdditionalMaterialSystem_Hybrid
		Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _AdditionalMaterialSystem_Dots
		Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetMaterialEntries:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialSystem/MaterialEntry>
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022F2080
		Ram Offset 0x1822f3280
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022F2150
		Ram Offset 0x1822f3350
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022F2190
		Ram Offset 0x1822f3390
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
