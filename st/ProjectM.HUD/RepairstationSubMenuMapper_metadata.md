Type: ProjectM.UI.RepairstationSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.RepairstationSubMenuMapper/WorkstationTarget
		ProjectM.UI.RepairstationSubMenuMapper/<>c__DisplayClass3_0

	Field: _RequirementDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InputDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F159A0
		Ram Offset 0x180f165a0
		Virtual Method Slot: 13

	Method: RequirementsFulfilled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F15B70
		Ram Offset 0x180f16770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer>
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F15CF0
		Ram Offset 0x180f168f0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
