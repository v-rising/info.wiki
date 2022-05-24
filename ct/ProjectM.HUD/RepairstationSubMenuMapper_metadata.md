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
		File Offset 0x0273C760
		Ram Offset 0x18273d960
		Virtual Method Slot: 13

	Method: RequirementsFulfilled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0273C930
		Ram Offset 0x18273db30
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
		File Offset 0x0273CAB0
		Ram Offset 0x18273dcb0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
