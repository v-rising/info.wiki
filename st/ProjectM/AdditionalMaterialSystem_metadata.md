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
		File Offset 0x00D4CE10
		Ram Offset 0x180d4da10
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04957150
		Ram Offset 0x184957d50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04957220
		Ram Offset 0x184957e20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04957260
		Ram Offset 0x184957e60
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
